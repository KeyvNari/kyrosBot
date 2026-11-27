# Removing non-free service dependencies: analysis and rewrite plan

Status: proposal. Nothing here is implemented yet. Written against `main` at `2ef781b` (OpenBot
1.2.1, `@copilotkit/*` 1.88).

## Summary

The npm packages from CopilotKit that this repo uses are all MIT (`@copilotkit/react-core`,
`@copilotkit/runtime`, `@copilotkit/shared`, `@copilotkit/learning`, `@copilotkit/aimock`). They are
not the problem. The non-free and CopilotKit-operated parts are elsewhere:

1. **The backend is not in this repository.** `server/`, `agent-computer/` and `supervisor/` exist
   neither here nor in the public upstream (`github.com/CopilotKit/OpenBot/tree/main/server` is a
   404). The server, the Bots' computers and the supervisor run from prebuilt images,
   `ghcr.io/copilotkit/openbot` and `ghcr.io/copilotkit/openbot-supervisor`, at the tag in
   `backend-images.env` (`docker-compose.yml:70-82,353,444`; `.github/workflows/images.yml:8-10`
   only pins them by digest). The package page says MIT, but the source is not published, so the
   only parts of the backend we can change are its configuration and its contract (`api/`).
2. **CopilotKit Intelligence is separately licensed and the server needs it to start.** It holds
   threads, the realtime gateway, memory, Automatic Learning and recordings, and gates the server
   on a licence or project key (`README.md:98,108-116`, `docs/configuration.md:23-81`).
3. **OpenBot Desktop's Self-Contained mode needs a CopilotKit account.** It needs one to get a
   local Intelligence licence through the CopilotKit CLI. It also sends telemetry to CopilotKit,
   and its updates, image mirror and security floor all come from CopilotKit infrastructure, signed
   with CopilotKit's keys.
4. **There are smaller optional dependencies:**
   - the Composio and Arcade app brokers, provisioned through a CopilotKit account
   - Parallel web research, on by default in the personal edition
   - PostHog telemetry through CopilotKit
   - Expo push and EAS builds for the phone app
   - the management agent's enrollment at `enroll.bot.copilotkit.ai`
   - hosted billing (`ops` authority)
   - the self-host banner and business links

Because (1) is closed, "rewriting the CopilotKit services" can't mean patching the server. Either
we build an Intelligence-compatible service that the closed server talks to (Strategy A), or we
write our own backend against the contract in `api/` (Strategy B). This plan recommends **B,
staged so that A's useful pieces are built first and reused.** The reasoning is under
[Strategy](#strategy).

---

## 1. Dependency inventory

Severity:
- **Blocker**: OpenBot doesn't run without it.
- **Major**: a core feature is lost without it.
- **Minor**: optional, or easy to turn off.

### 1.1 Closed backend images: Blocker

| What | Where |
|---|---|
| Server, migrations, scheduled work, computers: one image | `docker-compose.yml:82` (`ghcr.io/copilotkit/openbot:${OPENBOT_BACKEND_TAG}`), `:353` |
| Supervisor (per-Bot computer containers) | `docker-compose.yml:444` |
| Tag source | `backend-images.env` (`OPENBOT_BACKEND_TAG=main`, a moving tag) |
| Pulled on every start | `scripts/start.sh:409` |
| CI only pins digests, never builds | `.github/workflows/images.yml:161-203` |
| Desktop pins digests from `container-images.json` | `desktop/src-tauri/src/deployment.rs:46-52,227` |

What this repo does build: the 15 `agent-*` harnesses (`.github/published-images.json`) and
`management-agent/`.

Everything server-side is inside these images: the API (482 operations in `api/openapi.yaml`),
the AG-UI runtime at `/api/copilotkit`, the policy and approval gateway, audit, the vault, the
broker adapters, Expo push, telemetry and the database migrations. The schema lives in the image
too ("The database schema and its migrations come with the server image", `docs/development.md:133`).

### 1.2 CopilotKit Intelligence: Blocker

| Capability | What it does for OpenBot | Client and contract touchpoints |
|---|---|---|
| **Durable threads** | Stores every run's events. The server rebuilds the thread on each run. One agent per thread, so a group conversation gets one thread per Bot. | `app/src/lib/copilot/bot-thread.ts:21-117`, `live-thread-updates.ts:80` (`ɵcreateThreadStore`), `/api/copilotkit/threads/{id}/messages` (`api/client-boundary.allow.ts:251`), `createConversationThread`/`getConversationThread` (`api/openapi/conversations.yaml:1322,1371`), `agent-langgraph-agui/src/whole_thread.py`, `agent-claude-sdk/src/replay.py` |
| **Realtime gateway** | Phoenix Channels socket that streams a run live and replays it from the start, for a reload or a second tab | `channel-chat.tsx:875-901` (`connectAgent`), `live-thread-updates.ts:101` (`copilotkit.intelligence?.wsUrl`), `broken-stream.ts`, `app/vite.config.ts:18,135`; AsyncAPI `threadStream`, `organizationThreadStream` (`api/asyncapi.yaml:54,209,318,533,549`); `createConversationJoinToken` (`conversations.yaml:63`); server proxy at `/api/intelligence/client` |
| **Memory and recall** | Stores memory content and ranks it with embeddings. OpenBot keeps the metadata Intelligence has no field for. Falls back to OpenBot's own tables when not entitled. | `app/src/lib/memory.ts:33`, `components/memory/memories.tsx:208`, `mobile/app/memory.tsx:28`, `api/openapi/memory.yaml` (`intelligence:` id prefix) |
| **Automatic Learning** | Learning containers, proposals, runs, published skills | `app/src/lib/learning/*`, `routes/_authed/admin/learning.tsx`, all of `api/openapi/learning.yaml`, `scripts/setup-learning.ts`, `learning-container.ts`, `learning-key.ts`, `self-hosted-learning.ts`, `start.sh:447-455` |
| **Recordings (trajectories)** | The Recorder extension streams browser events straight to the gateway | `extension/src/offscreen/streamer.ts`, `grant.ts`, `content/collector.ts` (`@copilotkit/learning`), `shared/recorder-api.ts:128,194-231`, AsyncAPI `trajectoryCapture` (`:280,386`) |
| **Organizations** | `OPENBOT_ORGANIZATION_AUTHORITY=intelligence-platform`: one Intelligence org, project and key per OpenBot org | `docs/configuration.md:146-149`, `api/openapi/organizations.yaml` |
| **Licence and entitlement** | The server refuses to start without a valid `COPILOTKIT_LICENSE_TOKEN` or an accepted project key. It also checks that Intelligence is at least `0.16.0-rc.12`. Entitlement gates memory and other features. | `docs/configuration.md:59-81`, `scripts/start.sh:606-612` (exits unless `licenseStatus=valid`), setup checklist `intelligence` item (`app/src/lib/setup/queries.ts:16`), `management-agent/src/agent.ts:393` |
| **Reserved paths** | Paths OpenBot may never use because Intelligence owns them | `api/intelligence-reserved.yaml`, redocly rule `openbot/no-intelligence-collision` |

Configuration that exists only for Intelligence:
- `INTELLIGENCE_API_URL`, `INTELLIGENCE_GATEWAY_WS_URL`
- `CPK_INTELLIGENCE_API_KEY` / `INTELLIGENCE_API_KEY`
- `INTELLIGENCE_GATEWAY_PROXY`, `INTELLIGENCE_BROWSER_GATEWAY_WS_URL`, `INTELLIGENCE_CONTAINER_*`
- `COPILOTKIT_LICENSE_TOKEN`
- `CPK_INTELLIGENCE_LEARNING_CONTAINER_ID`, `CPK_INTELLIGENCE_SKILLS_REVISION`
- `INTELLIGENCE_SERVICE_TOKEN`, `INTELLIGENCE_PROJECT_ID`
- `INTELLIGENCE_PLATFORM_*`
- `DEPLOYMENT_ID` (the thread-id prefix)

### 1.3 OpenBot Desktop: Blocker for Self-Contained mode

| Dependency | Where | Effect if unavailable |
|---|---|---|
| CopilotKit account sign-in (`dashboard.copilotkit.ai/cli-auth/device`) plus developer-edition terms | `desktop/src/CopilotKitAccount.tsx`, `CopilotKitSignInWait.tsx`, `App.tsx:1444-1453,1667`; IPC `sign_in_to_copilotkit`, `local_eval_terms`, `set_up_local_eval` (`src-tauri/src/main.rs:11754-12412`); `local_eval.rs:3410,1369,3352` | Setup can't finish |
| Bundled CopilotKit CLI (`pkg.pr.new/CopilotKit/Intelligence/copilotkit@…`) that installs Intelligence on k3d from `ghcr.io/copilotkit/intelligence/*` | `desktop/intelligence-cli.json`, `scripts/cli-bundle.ts`, `src-tauri/build.rs:174`, `local_eval.rs:2833,2852`, `cli_release.rs`, `local_images.rs:69,120`, `intelligence_bridge.rs` | No Self-Contained mode |
| Chat gate: licence must be `valid` | `desktop/src/localEvalCli.ts:647-666`, `localReadiness.ts:464-543` | Chat is blocked when the licence expires. There is no automatic renewal. |
| Composio key provisioning at sign-in | `src-tauri/src/composio.rs`, `local_eval.rs:707,3524` | Not fatal: no apps |
| Telemetry to `telemetry.copilotkit.ai/ingest` (PostHog), and account linking | `desktop_telemetry.rs:138,224-470`, `telemetry.rs:1952`, `telemetry.compose.yml` | Not fatal. It is on by default. |
| Update feed and image or download mirror at `downloads.copilotkit.ai` (CloudFront `copilotkit-openbot-downloads`) | `tauri.*-signing.conf.json`, `app_update.rs:110`, `deployment.rs:598-640`, `deployment_release.rs:266`, `image_mirror.rs:48`, `machine_size.rs:300` | Falls back to GitHub and ghcr.io. The trust keys are CopilotKit's. |
| Security floor (Ed25519 keys in `shared/security-floor.json`) | `security_floor.rs:68`, `.github/workflows/security-floor.yml` | Uses the last verified floor. Above the floor, CopilotKit can stop a local backend. |
| OpenBot Cloud (`api.open.bot`, `my.open.bot`) and move to cloud | `desktop/src/CloudSignIn.tsx:12`, `move_to_cloud.rs`, `desktop_move.rs` | Hidden unless `VITE_OPENBOT_CLOUD_ENABLED` |

### 1.4 Optional and minor dependencies

| Dependency | Where | Free alternative already present |
|---|---|---|
| Composio (`backend.composio.dev`) and Arcade brokers, provisioned through the `copilotkit` CLI | `scripts/setup-composio.ts:128`, `scripts/copilotkit-cli.ts:121`, `start.sh:314`, `api/openapi/apps.yaml:1448` (`directoryProvider`), `app/src/lib/plugins/provider-vocabulary.ts`, `routes/.../plugins/{composio,arcade}.tsx` | MCP servers by URL with standard MCP OAuth (`docs/plugins/mcp-by-url.md`); native OAuth connectors with your own client IDs |
| Web research: Parallel (on by default in personal edition), Exa, Firecrawl | `docs/web-research.md`, `shared/research.ts:50-57` | Self-hosted SearXNG behind an MCP server |
| Product telemetry through `@copilotkit/shared` to PostHog; runtime calls `telemetry.copilotkit.ai`, `cdn.copilotkit.ai` | `docs/TELEMETRY.md`, `COPILOTKIT_TELEMETRY_DISABLED`, `DO_NOT_TRACK` | OTEL export (`OTEL_EXPORTER_OTLP_*`) |
| Management agent enrollment at `enroll.bot.copilotkit.ai`, with heartbeat and signed commands | `management-agent/`, `shared/management-contract.ts:35,589-596`, `routes/_authed/admin/management.tsx` | Off without `COPILOTKIT_LICENSE_TOKEN`; `management.enabled=false` |
| Hosted billing (`ops` authority, `getOrganizationPlan`, `/api/auth/hosted/checkout`) | `api/openapi/organizations.yaml:242-260,1668` | `local` authority answers `not_required` |
| Expo push and EAS builds | `mobile/src/notifications.ts:18-36`, `mobile/app.config.ts:5`, `.github/workflows/mobile-build.yml`, `EXPO_*` | `getDevicePushTokenAsync` with your own FCM/APNs; local `expo prebuild` builds. Web push (VAPID) is already self-contained. |
| Marketing: self-host banner, `open.bot/business`, Calendly | `OPENBOT_SELF_HOST_BANNER`, `shared/openbot-for-business.ts`, `app/src/components/onboarding/booking-calendar.tsx` | Remove |
| CI: `renovate.json` extends `local>CopilotKit/renovate`; custom `openbot-*-16core` runners; model-compat jobs | `.github/workflows/*` | Inline the Renovate config; use standard runners |

Not a concern: AG-UI, MCP, the user's chosen model provider, Twilio, SES, OpenTag and OTEL. These
are the user's own choice, or standard protocols.

---

## 2. Strategy

### Option A: an open Intelligence-compatible service, keeping the closed server

Implement the Intelligence HTTP and Phoenix-socket API that the closed server and the browser call:
threads, the gateway, memory, learning and entitlement.

- **For:** the smallest code. The app and the closed server stay as they are.
- **Against:**
  - The API Intelligence exposes is undocumented here. We would have to reverse-engineer it from
    traffic, and it changes with every release (the server already checks
    `>= 0.16.0-rc.12`).
  - The server still requires a licence token or a key Intelligence "accepts". Satisfying that
    with a stub means defeating a licence check of a separately licensed product. **We should not
    do that.**
  - We would still depend on a closed image on a moving tag, with no way to fix bugs in it.

### Option B: our own backend implementing the contract in `api/` (recommended)

`api/openapi.yaml`, `api/asyncapi.yaml`, `shared/` and every client are MIT and in this repo.
Write a server that implements that contract, with Postgres + pgvector in place of Intelligence.
Use `@copilotkit/runtime` (MIT) only as an AG-UI library, with no Intelligence adapter.

- **For:**
  - We own the whole stack and can fix any bug.
  - No licence questions.
  - The clients barely change, because the contract is the seam.
- **Against:**
  - It is large: 482 operations.
  - Parity with a moving upstream is not a goal. We have to pick a subset.

**Recommendation:** B, staged:
- First a minimal backend that makes the web app usable end to end.
- Then the features in order of value.
- The Desktop shell last.

This is a new backend, not a migration of the existing database. An existing deployment's data
stays in the closed server's schema. See [Migration of existing installs](#6-migration-of-existing-installs).

---

## 3. Target architecture

```
app / mobile / extension / desktop  ──(unchanged contract: api/openapi.yaml + api/asyncapi.yaml)──▶
  kyros-server  (new, Bun + Hono, TypeScript, in this repo under server/)
    ├─ REST (openapi.yaml), generated types and request validation from the spec
    ├─ /api/copilotkit           AG-UI runtime (@copilotkit/runtime, no Intelligence)
    ├─ /api/v2/.../realtime      own run-stream socket (replaces the Intelligence gateway)
    ├─ thread store              Postgres: threads, events (append-only), snapshots
    ├─ memory                    Postgres + pgvector, local embeddings (e.g. TEI / Ollama)
    ├─ learning (later)          jobs over stored threads → skill proposals
    ├─ policy / approvals / audit / vault (Postgres, KEY_ENCRYPTION_KEY envelope encryption)
    └─ connectors                MCP-by-URL + native OAuth; broker interface (Composio optional)
  kyros-supervisor (new)  ──▶ per-Bot computer containers (Chromium + shell), Docker API
  agent-* harnesses (existing, AG-UI) — unchanged
```

Design rules:
- **The contract is the boundary.** Every client keeps calling the same operations. Operations not
  implemented yet return `501` with a problem `code` (`not-implemented`). The app's capability query
  (`deploymentCapabilitiesQueryOptions`) hides the matching screens. This keeps to
  [api-and-migrations.md](api-and-migrations.md): we add capabilities and never remove anything a
  released app uses.
- **Every service behind an interface:**
  - `ThreadStore`, `RunStream`, `MemoryStore`, `Embedder`, `LearningEngine`, `AppBroker`,
    `PushSender`, `Telemetry` and `UpdateFeed`, each with a free default implementation.
  - Composio, Arcade and Expo become optional adapters, not defaults.
- **No licence or entitlement gate.** The entitlement endpoints answer from configuration:
  everything enabled, `plan: not_required`.

---

## 4. Work plan

The estimates are rough, for one experienced engineer, and assume the AI-assisted pace this repo is
already built at.

### Phase 0: groundwork (about 1 week)
- Freeze a baseline: pin `OPENBOT_BACKEND_TAG` to a release tag rather than `main`, so the reference
  server stops moving while we build against it.
- Record the reference server's traffic (HAR plus server logs) for the main flows: sign-in, send a
  message, stream, reload mid-run, approval, a group conversation. These become contract tests.
- Choose the subset for v1. The table in Phase 1 is a proposal.
- Turn off what can already be turned off:
  - `OPENBOT_PRODUCT_TELEMETRY=false`, `COPILOTKIT_TELEMETRY_DISABLED=true`, `DO_NOT_TRACK=1`
  - `OPENBOT_SELF_HOST_BANNER=false`
  - no `COMPOSIO_API_KEY`
  - Parallel research off
  - `management.enabled=false`

### Phase 1: minimal backend, web app end to end (about 4–6 weeks)

| Area | Operations (from `api/openapi/*.yaml`) | Notes |
|---|---|---|
| Auth | sign-in, sessions, OAuth + PKCE for clients | Better Auth, as the app already expects its cookie |
| Organizations | `local` authority only, `default` org | `getOrganizationPlan` → `not_required` |
| Bots and model connections | `bots.yaml`, `model-connections.yaml`, `agents.yaml` | AG-UI endpoints: the built-in Bot and the `agent-*` harnesses |
| Conversations | `conversations.yaml`, including `createConversationThread`, `getConversationThread`, `createConversationJoinToken` | Thread ids keep their current shape, `DEPLOYMENT_ID` prefix included |
| Runtime | `/api/copilotkit` (info, run, connect, `threads/{id}/messages`) | `@copilotkit/runtime` with a Postgres thread store. `/info` reports `licenseStatus` as not applicable, and the clients get a flag to ignore it. |
| Run stream | `threadStream`, `organizationThreadStream` | See 4.1 |
| Admin settings and setup checklist | `admin-settings.yaml` | Drop the `intelligence` checklist item, or make it always pass |

Deliverable: `docker compose up` with `server` built from `server/` in this repo. No `INTELLIGENCE_*`
variables, no licence token, and no `ghcr.io/copilotkit` image except the agent harnesses, which we
also rebuild from here.

#### 4.1 Replacing the realtime gateway
The app joins a run with `copilotkit.connectAgent` and reads `copilotkit.intelligence?.wsUrl`
(`live-thread-updates.ts:101`). Two ways to replace it:

1. **Preferred: plain AG-UI over SSE with resumable replay.** The server appends every AG-UI event
   to `thread_events (thread_id, seq, event jsonb)`. `connect` replays from `seq 0`, or from a
   `Last-Event-ID`, then tails new events through Postgres `LISTEN/NOTIFY`. The app then uses
   `@copilotkit/react-core` without an Intelligence URL. This needs changes in
   `live-thread-updates.ts`, `channel-chat.tsx` and `broken-stream.ts`, and removes the Phoenix
   dependency altogether.
2. **Compatible: a Phoenix Channels–compatible socket** (the `phoenix` JS protocol is open) at the
   same paths, so released apps keep working unchanged. Build this only if released clients that
   can't be updated must keep working against the new server.

Do (1) for our own clients. Add (2) only if old Desktop or mobile builds have to keep working.

### Phase 2: computers and governance (about 4–6 weeks)
- **`kyros-supervisor`:**
  - Creates per-Bot computer containers from an image we build (Chromium + CDP, a shell,
    a workspace volume).
  - Follows the network isolation rules already documented in `docker-compose.yml`.
- **APIs:** `computers.yaml`, `browsers.yaml`, `computer-steps`, `saved-logins`.
- **The gateway:**
  - Resolves each tool call, decides it against policy and writes an audit row.
  - Handles approvals: `approvals.yaml`, `bot-grants.yaml`, `audit-events.yaml`.
- **Vault:** envelope encryption with `KEY_ENCRYPTION_KEY`. `passwords-and-recorder.yaml` covers
  passwords only.

### Phase 3: memory, connectors and research (about 3–4 weeks)
- **Memory** (`memory.yaml`):
  - Store memories in Postgres + pgvector, with hybrid recall (BM25 via `tsvector`, plus cosine).
  - The `Embedder` interface comes with an OpenAI-compatible default, so it can point at
    TEI or Ollama locally.
  - Keep accepting the `intelligence:` id prefix on reads, so stored references still resolve.
- **Connectors:** `connections.yaml` and `apps.yaml` with MCP-by-URL and native OAuth as the
  defaults. An `AppBroker` interface lets Composio or Arcade be added as optional adapters behind a
  key. `directoryProvider` stays an open enum, with a new `mcp-registry` value for a self-hosted
  directory.
- **Web research:** a default free mapping from `shared/research.ts` to a self-hosted SearXNG MCP
  server, keeping Exa and Firecrawl as opt-ins. Remove the Parallel auto-enable.
- **Skills, schedules (routines), notifications and web push:** `skills.yaml`, `schedules.yaml`,
  `notifications.yaml`, `web-push.yaml`.

### Phase 4: Learning and the Recorder (about 4 weeks, optional)
- **Recordings:** a recording ingest endpoint for the Recorder, on our socket or as batched HTTP
  `POST` (the extension already batches 64 KB). It replaces `trajectoryCapture`. Keep
  `createTrajectoryCollector` from `@copilotkit/learning` (MIT) on the client.
- **`LearningEngine`:** a scheduled job runs the user's model over recent threads and recordings and
  writes proposals into `learning.yaml`'s shapes. Approving a proposal publishes a skill.
- **Remove the Intelligence scripts:** `scripts/setup-learning.ts`, `learning-container.ts`,
  `learning-key.ts`, `self-hosted-learning.ts`, and the learning step in `start.sh`.

### Phase 5: OpenBot Desktop (about 4–6 weeks)
- **Remove the account and licence step:**
  - Delete the `account` step (`App.tsx:1444-1453,1667`), `CopilotKitAccount.tsx`,
    `CopilotKitSignInWait.tsx`, the `local_eval*` IPC, `cli_release.rs`, `intelligence_bridge.rs`,
    `intelligence-cli.json` and `scripts/cli-bundle.ts`.
  - The chat gate (`localEvalCli.ts:647-666`) becomes "the server is healthy".
- **Images:** Self-Contained runs only our images through Compose, so k3d is no longer needed.
  Drop the `ghcr.io/copilotkit/intelligence/*` pre-pulls in `local_images.rs`.
- **Telemetry:**
  - Off by default, or removed.
  - Delete `link_account_*`.
  - Point `COPILOTKIT_TELEMETRY_URL` nowhere, or drop the module.
- **Distribution, under our control:**
  - Replace the updater endpoints and minisign pubkey in `tauri.*-signing.conf.json`.
  - Replace `LATEST_FEED` (`deployment_release.rs:266`), `DOWNLOADS` (`deployment.rs:598`),
    `MIRROR` (`image_mirror.rs:48`) and the `machine_size.rs:300` reachability check.
  - Replace the security-floor keys in `shared/security-floor.json`. Our own signing keys and
    workflows (`downloads-sync.yml`, `security-floor.yml`) point at our bucket and GitHub releases.
- **Cloud and Composio:**
  - Remove OpenBot Cloud and move to cloud (`CloudSignIn.tsx`, `move_to_cloud.rs`,
    `desktop_move.rs`), or point them at our own hosting.
  - Composio provisioning (`composio.rs`) becomes "paste your own key", or is removed.

### Phase 6: mobile, management and clean-up (about 2 weeks)
- **Push:** a `PushSender` interface with direct FCM/APNs. The mobile client uses
  `getDevicePushTokenAsync`. Keep Expo as an option.
- **Builds:** document local builds (`expo prebuild` + Gradle/Xcode) beside EAS.
- **Management agent:** remove it and `routes/_authed/admin/management.tsx`, or point
  `ENROLLMENT_URL` (`shared/management-contract.ts:589`) at our own service.
- **Marketing and hosted billing:**
  - Remove the business, Calendly and self-host-banner code.
  - Remove the `ops` and `intelligence-platform` authorities.
- **CI:** inline the Renovate config, move off the `openbot-*-16core` runners, and drop
  `api/intelligence-reserved.yaml` and its redocly rule once no client dials Intelligence.
- **Documentation:** rewrite README, `docs/architecture.md`, `docs/configuration.md`,
  `docs/development.md` and `.env.example` without Intelligence.

---

## 4a. Bot framework adapters (`agent-*`): kept

The 15 harnesses are built from this repo and are open source:
- Python: ADK, AG2, Agno, Antigravity, Claude Agent SDK, CrewAI, LangGraph, Langroid,
  LlamaIndex, Microsoft, OpenAI Agents, Pydantic AI, Strands
- TypeScript: `agent-langgraph-ts`, `agent-mastra`

None of them calls Intelligence or a CopilotKit service. Each one wraps the framework's own
published AG-UI integration (CrewAI is a single `ag_ui_crewai` import). The mentions of Intelligence
in `whole_thread.py`, `replay.py` and `system_prompt.py` are comments only. `COPILOTKIT_OPENAI_API`
is only a setting name.

They survive as long as the new server keeps the contract they already meet:

| Contract | Where it is defined or checked |
|---|---|
| Serve AG-UI on a port and answer `/health` | each `agent-*/src/main.py` / `src/*.ts` |
| Accept only requests carrying `x-openbot-agent-token` = `MANAGED_AGENT_TOKEN` | e.g. `agent-crewai/src/main.py` (`TOKEN_HEADER`) |
| Every run carries **the whole thread** in `input.messages`, behind two system messages (the standing role, then the granted-tools summary). Harnesses keep no memory between runs. | `shared/harness_contract.py` (contract test), `whole_thread.py`, `replay.py` |
| Model chosen by `BOT_PROVIDER` / `BOT_MODEL` and the run's model key | `shared/model_providers`, `shared/run_model_key` |
| Governed tool calls go back to the server at `POST /api/agent-tools/call` with `AGENT_TOOL_TOKEN` | `agent-langgraph-agui/src/tool_runtime.py:604-631`, `agent-langgraph-ts` |
| Harness registry and own tools | `shared/harnesses.json`, `harnesses.ts`, `harness-own-tools.ts`; `api/openapi/agents.yaml` |

For the new server this means:
- In Phase 1, the `ThreadStore` must rebuild the whole message list on every run, which is what
  Intelligence did before. The server sends it with the two system messages and the token header.
- `/api/agent-tools/call` belongs in Phase 2 with the policy gateway.
- Run `shared/harness_contract.py` and each harness's tests against the new server in CI.

---

## 4b. Docker, Kubernetes and Helm

| Piece | State today | Plan |
|---|---|---|
| `docker-compose.yml` | In the repo and open. It pulls `server`, `agent-computer` and `supervisor` from `ghcr.io/copilotkit/*` (`:82,353,444`) and runs Postgres (`pgvector/pgvector:pg17`). | **Keep the file and its network isolation** (the `data` network that keeps Postgres away from the Bots' computers). Switch the three images to `build:` from `server/`, `computer/` and `supervisor/` (or to our own registry). Remove the Intelligence variables (`:146-164,184`) and the unused `migrate` and `worker` services. |
| Harness and management-agent Dockerfiles | In the repo, built by `.github/workflows/images.yml` | Keep. Push to our own `ghcr.io/<owner>/…` (`publish-release.yml` already uses `ghcr.io/<repo>`). |
| Server, computer and supervisor images | Closed and pulled; `images.yml:161-203` only pins digests | New Dockerfiles in Phase 1 and Phase 2. Add them to `.github/published-images.json` so CI builds, signs (cosign) and pins them like the harnesses. |
| **Helm charts** `openbot` and `openbot-bundle` | **Not in the repo.** `publish-release.yml:447-456` fetches them by digest from what the closed images published (`scripts/release-files.sh`). `openbot-bundle` installs **Intelligence**, which needs a trial or production licence. Both install the **management agent**, which reports to CopilotKit. | **Write our own chart, `kyros`, under `deploy/helm/`** (new phase 2b, about 2–3 weeks): server Deployment + Service + Ingress/HTTPRoute, Postgres (Bitnami/CloudNativePG subchart, or external), generated Secrets (`KEY_ENCRYPTION_KEY`, tokens), optional harness Deployments, supervisor with RBAC to create computer pods, NetworkPolicies mirroring the Compose isolation, optional embeddings server (TEI) for memory. No Intelligence, no management agent by default. |
| Computers on Kubernetes | Inside the closed server and supervisor: one pod per person or Isolated Bot, selected by `COMPUTER_SANDBOX_NAMESPACE` and `COMPUTER_SANDBOX_IDLE_AFTER` (`docs/configuration.md:967-968`) | `kyros-supervisor` gets two back ends behind one interface: the Docker API (Compose and Desktop) and the Kubernetes API (pods, a PVC per workspace, idle suspend). Also open to Daytona, E2B or Modal later. |
| Desktop's local cluster | k3d exists only to run the local Intelligence | Removed in Phase 5. Desktop goes back to plain Podman or Docker Compose. |
| Upgrades | `docs/kubernetes-upgrades.md` and `managed-upgrades.md` assume the management agent and CopilotKit's service | Plain `helm upgrade`. The server runs its own migrations at start, as it does today. Keep `release-policy.json` and the release manifest, signed with our own keys. |

---

## 5. Risks and open questions

- **Size.** 482 operations is a lot. Without strict subsetting (501 plus capability flags), Phase 1
  doesn't end. Track coverage per `api/openapi/*.yaml` file.
- **Upstream drift.** Once our server exists, merging upstream (`docs/upstream-upgrades.md`) gets
  harder for anything that touches server behaviour. Decide early whether to follow upstream
  clients at all, or fork for good.
- **Released clients.** Any app already shipped against the closed server expects the Phoenix
  gateway. If such clients exist for this fork, the compatible socket in 4.1 becomes required.
- **Licences of what we reuse.** `@copilotkit/*` packages are MIT, but `@copilotkit/shared` pulls in
  `@copilotkit/license-verifier` and sends telemetry by default. Check that neither is on our code
  path, or wrap them. Don't vendor anything from the closed images.
- **Security parity.** The closed server has a deep security model: network isolation, the policy
  gateway, audit, and the install token for the personal edition. Treat Phase 2 as
  security-critical and give it a dedicated review.

## 6. Migration of existing installs

The closed server's schema isn't published, so there is no in-place migration. Offer an export and
import tool instead:
- read conversations through the existing API (`getConversationThread`, `/threads/{id}/messages`)
- read memories through `listMemories`
- read Bots, skills and schedules through their list operations
- write all of it into the new server through the same contract

This only works while the old server and Intelligence are still running and licensed. Run it
before switching over.

## 7. First concrete steps

1. Pin `backend-images.env` to the current release tag and apply the "turn off" settings in Phase 0.
2. Add `server/` with a Hono skeleton:
   - request validation generated from `api/openapi.yaml` (orval is already in the repo)
   - `501 not-implemented` by default for every operation
   - a contract test that walks the spec
3. Implement auth, organizations (`local`), Bots, conversations, and `/api/copilotkit` with a
   Postgres `ThreadStore`. Then replace the run stream in the app (4.1, option 1).
