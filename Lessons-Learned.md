# NoLift (`ai-powerlifting` / `IF`) — Chronological Architecture & Lessons Learned (Wiki Template)

> Replace the `_fill in_` bullets with your own words.

---

## Era 1 — Discord AI Bot, Agent Harnesses & Early Prototypes (2026-01-18 → 2026-04-21)

### Anchors
- `2026-01-18` (`d10c8a0`) → `2026-04-21` (`c0c4a0c4`)
- Parent repo: `discord-ai-bot` (`IF`)

### Architectural Changes & What Was Built
- Started as a Python Discord bot (`app/bot.py`) forwarding messages to `N8N_WEBHOOK_URL`, backed by Terraform (`dynamodb.tf`, `sqs.tf`, `kubernetes.tf`, Packer `build.pkr.hcl`).
- Rebuilt in TypeScript (`2026-01-23` `01fd598`) with a custom agentic loop (`loop.ts`), LiteLLM router, DynamoDB execution/session tracking, and a 16-flow prompt pipeline (`simple`, `sequential-thinking`, `agentic`, `angel-devil`, `dialectic`, `adversarial`, `branch`, `consensus`, `chain-of-verification`, `delphi-method`, `backcasting`, `breakglass`, etc.) with per-flow temperatures (`077d551`) and a 4-tier cost ladder (`escalation.ts`).
- Replaced custom TS loop with hand-written LangGraph-style TS graphs (`2026-02-07` `d2f0447`, `9ccea77`), then deleted the entire TS app (`2026-02-12` `4364a85`).
- Rebuilt `app/` in Python (`2026-02-17` `42e8ea4`: FastAPI/httpx/Pydantic) → real Python `langgraph` (`2026-02-22` `d4061e0`) → **OpenHands SDK + MCP + ChromaDB** (`2026-02-27` `ed49914`, `fe96249`).
- Added SQLite WAL conversation-shift tracking (`2026-03-01` `e3cee6e`) and `orchestrator/` (`analyzer.py`, `executor.py`, `2026-03-06` `9309eca`).
- Replaced scoring router (`decision.py`, `scorer.py`, `topic_shift.py`) with `specialists.py`, `tiering.py`, and `tools/subagents.py` (`2026-03-11` `3a2e3ed`).
- Migrated execution from Docker Compose to Kubernetes (`2026-03-17` `46aa66c`), introduced web portals (`main-portal`, `finance-portal`, `health`, `2026-03-14` `3380098`) and LanceDB.
- Expanded config-driven specialists to 50–54 YAML/Jinja definitions (`2026-03-31` `c3ef0cb`, `2026-04-03` `95c3bd6`), added context-size model tiering (`tiers.yaml`, `2026-04-05` `dad7f8e`), and added Claude Code safety hooks (`guard-bash.sh`, `guard-kubectl.sh`, `7c31b21`).
- Moved powerlifting/health logic into MCP tool format (`tools/health/core.py`, OpenPowerlifting rankings, program import, `2026-04-08`–`19`).

### Explored / Alternatives Tried
- Agent harnesses: n8n → custom TS loop → TS LangGraph-style graphs → Python `langgraph` → OpenHands SDK.
- Chat adapters: Discord vs Stoat (`kubernetes-stoat.tf`, `stoat.js`, added `2026-02-03`–`06`, deleted `2026-02-07`).
- Reasoning strategies: 16 explicit multi-perspective / verification flows vs simple `thinking_mode` + tiered models.
- Routing: weighted scoring router vs planner + specialist handoff vs subagent delegation (`delegation.py` existed 5 days before folding into `subagents.py`).
- Vector memory: ChromaDB vs LanceDB.

### What Worked
- Model tiering by cost and context window (`tiers.yaml`), cheap models for bounded work and frontier models for coordination.
- Explicit bounded subagent delegation (`subagents.py`) over standalone classifiers/scorers.
- External safety hooks protecting live cluster workloads.
- Exposing domain logic behind uniform MCP tool contracts.

### What Didn't Work / Retired
- n8n webhooks (5 days), custom TS agentic loop (~2 weeks), TS LangGraph-style graphs (5 days), Python `langgraph` (5 days), Stoat integration (4 days).
- 16-flow reasoning taxonomy (`consensus`, `delphi-method`, `adversarial`, etc.) — collapsed down to lightweight thinking modes.
- Scoring router (`decision.py` / `scorer.py` / `topic_shift.py`) and standalone `delegation.py`.

### My Notes (Fill In)
- **What I did / why I built it this way:** _fill in_
- **What actually worked best:** _fill in_
- **What broke or wasn't worth it:** _fill in_

---

## Era 2 — Powerlifting Portal, OpenCode & Fission Nano-Functions (2026-04-21 → 2026-09-13)

### Anchors
- `2026-04-21` → `2026-09-13`
- ADRs: `ADR 0001` (Fission nano-functions — Historical/Superseded), `ADR 0002` (Authentik IDP), outer `ADR-0001`/`0002` (deleted `30ebf49`)

### Architectural Changes & What Was Built
- Built core powerlifting portal features: login, INOL, IPF GL, heatmaps, competition context, block analysis/exports, rest timer, PWA (`2026-04-21` → `2026-06-14`).
- Pivoted agent runtime from OpenHands to **OpenCode flow + MCP tool runtime** (`2026-05-16` `1b679ff`, `2fab3e4`, merged `PR #2` `2026-05-25`).
- Added DynamoDB execution registry/queue (`execution_store.py`, `task_worker.py`, `outbound_queue.py`, `2026-05-31`–`06-01`), file-per-channel/run state (`plan.task.<id>.run.<id>.md`).
- Deployed **Fission serverless nano-functions** (`ADR 0001`, `2026-06-10` → `2026-07-15`): ~94–95 `pl-fn-*` scale-to-zero functions + `pl_authorizer` + `tool_registry` + CloudFront CDN + `master-sync` & `video-thumbnail` AWS Lambdas.
- First Argo CD experiment (`2026-06-17` `f8a943f`), removed 7 days later (`2026-06-24` `5807f52`) in favor of pinned ECR image digests in Terraform.
- Added Authentik OIDC + direct Discord Passport login + Valkey sessions + PyCasbin Athlete/Coach/Handler grants (`ADR 0002`, `2026-07-02`).
- Added `.claude/hooks/guard-destructive.sh` (`2026-07-04` `17cbf9a`) blocking `terraform destroy`, non-targeted `terraform apply`, `kubectl cordon/drain`, and destructive actions on `if-agent-api`.
- Deployed Valkey (`2026-07-15` `faf6efe`), followed by a 2-month design/rewrite period (`2026-07-15` → `2026-09-14`).

### Explored / Alternatives Tried
- Uniform scale-to-zero Fission nano-functions for every feature vs two-tier (nano only for pandas/scipy) vs grouped services.
- Argo CD (attempt #1 with Terraform-managed manifests) vs direct Terraform apply with pinned digests.
- DynamoDB execution queue vs file-based channel/run state (`channel-plan.md`).
- Authentik internal RBAC policy bindings + Postgres migration (rejected in `ADR 0002` clarification) vs PyCasbin + DynamoDB/S3.

### What Worked
- Separating Person / Athlete / Coach / Handler roles with Athlete-owned PyCasbin grants and competition-tied expiration.
- Separating `master-sync` and `video-thumbnail` as true AWS Lambdas.
- PreToolUse safety hooks (`guard-destructive.sh`) with asymmetric protection (protect `if-agent-api`, allow mutating recoverable portal apps).
- Exact Decimal-before-write rule for DynamoDB (eliminating Python float/`default=str` serialization bugs across 143 handlers).

### What Didn't Work / Retired
- **Fission nano-functions**: 591 MB cold pulls (~42s), intermittent 502s, skipped `pip install` (`BUILDSTATUS: none`) masked by `|| true` in `fission_build.sh`, fetcher OOMs at 1Gi, HTTP 413 on `analyze_rpe_drift`, and pods stuck `Pending` on a single 16-core node at 97% baseline CPU / 101% memory limits.
- **File-based channel/run concurrency**: fragile locking (600s lock holds), duplicate helper definitions, and status-transition races.
- **Argo CD attempt #1**: removed after 7 days before secrets/private-value injection was solved cleanly.
- **OpenCode subprocess + planner handoff loops**: retired in the September rewrite.

### My Notes (Fill In)
- **What I did / why I tried Fission & OpenCode:** _fill in_
- **What actually broke operationally:** _fill in_
- **Why the 2-month design gap happened / what changed in my thinking:** _fill in_

---

## Era 3 — Retiring Fission, 18 Domain Services, Native Codex & CDN Media (2026-09-14 → 2026-11-10)

### Anchors
- `2026-09-14` (`2649596`, `0d816a81`) → `2026-11-10`
- ADRs: `ADR 0003` (Verified Identity & Access), `ADR 0004` (CDN Media), `ADR 0005` (Domain Code Lives in Services)

### Architectural Changes & What Was Built
- **Retired Fission** (`ADR 0005`, `0d816a81`, full deletion `2026-10-15` `7367a3d6`, `-6,596` lines) and moved domain capabilities into standalone HTTP/MCP services dispatched via typed `operations/*.json` manifests (`155` deterministic operations vs `13` AI operations).
- Outer repo rewrite (`2026-09-14` `2649596`): tried SQLite WAL execution queue (`rewrite.md`, `2026-09-13`) for 1 day, then pivoted immediately (`native-conversations.md`, `2026-09-14`) to **persistent native Codex threads** (`openai-codex==0.154.0`) with Landlock container sandboxing, fail-closed tool-policy hooks (`tool_policy.py`), and a 2-conversation / 2-child concurrency cap.
- Enforced verified identity subjects only (`iss+sub` or Discord user ID — never email/display name) and public profiles as read grants (`ADR 0003`).
- Moved media delivery off backend proxying onto **CloudFront + S3 OAC** (`ADR 0004`, `2026-09-26`): unsigned immutable `thumbnails/*` + 72h daily-aligned signed URLs for videos.
- Migrated Discord bot to `pl-coach-discord` (`2026-11-02` `aeebbc66`).
- Built initial semantic prompt cache (`pl-prompt-cache` Qdrant + `pl-prompt-cache-mcp` + Valkey exact cache, `2026-11-05`–`06` `c5ed09d1`, `9967c7f2`; semantic layer disabled `2026-11-09` `f11cbee6`).

### Explored / Alternatives Tried
- SQLite WAL execution queue (1 day) vs persistent native Codex conversations.
- Proxying videos/thumbnails with `Cache-Control: no-store` vs CloudFront signed URLs (72h TTL / 96h max revocation lag).
- Exact Valkey prompt cache vs Qdrant semantic cache with LLM judge vs content-hashed report cache.
- Subscription-priced Codex (capped at 2 concurrent conversations, no paid fallback) vs pay-per-token API.

### What Worked
- Typed `operations/*.json` manifests maintaining HTTP/MCP parity across domain services without Fission packaging overhead.
- CloudFront + S3 OAC eliminated `pl-videos` OOMs and broken thumbnail grids.
- Native fail-closed tool policy hooks + Landlock sandbox outside the model prompt.
- Content-hashed AI report generation cache (`analysis-cache`) with attempt guards.

### What Didn't Work / Retired
- Backend-proxied media (`no-store`) caused OOMs and intermittent thumbnail failures.
- SQLite WAL queue replaced after 1 day.
- Signed per-operation principals (`ADR 0003`) — superseded 2 months later by Istio Ambient SPIFFE identity (`ADR 0006`).
- Initial Python semantic prompt-cache integration disabled within days.

### My Notes (Fill In)
- **What I did / why I moved from queue → native threads in 1 day:** _fill in_
- **What worked about the service manifests & CDN cutover:** _fill in_
- **What didn't work (subscription cap, Qdrant cache, etc.):** _fill in_

---

## Era 4 — Istio Ambient Mesh, Authentik-Only Login, Rust & Go Rewrites (2026-11-11 → 2026-11-25)

### Anchors
- `2026-11-11` → `2026-11-25`
- ADRs: `ADR 0006` (Ambient Mesh & Authentik-Only Login)
- PRs: `#2` (Rust analytics/rankings), `#3` (Ambient mesh), `#10`, `#11`, `#14`, `#22`, `#28`, `#36`

### Architectural Changes & What Was Built
- **Istio Ambient Mesh + Authentik-only login (`ADR 0006`, `PR #3`)**: retired Passport sessions, direct Express Discord OAuth, `pl-security`, and signed operation principals. Authentik became sole OIDC authority; OAuth2 Proxy owns Valkey browser sessions; `ztunnel` STRICT mTLS + `nolift-waypoint` + SPIFFE `AuthorizationPolicy` enforces service-to-service identity (`X-PL-Source-Principal`).
- **LiteLLM Gateway (`2026-11-13`)**: deployed `ghcr.io/berriai/litellm:v1.108.8` + CNPG `litellm-postgres` + Authentik SSO (`llm.nolift.training`) to centralize provider keys and model aliases (`pl-analysis`, `pl-standard`, `pl-light`, `pl-strong`, etc.).
- **Python → Rust heavy compute (`PR #2`, `PR #36`)**:
  - Rewrote `pl-analytics` and `pl-rankings` in **Rust** (removed pandas/numpy/scipy + Node sidecar `ANALYTICS_NODE_TOKEN`, cut memory to 256–512Mi).
  - Rewrote `pl-imports` in **Rust** (`PR #36`, later adding `ironcalc` in `PR #76` for uncached `.xlsx` formulas).
- **Python → Go domain services (`PR #2`, `#10`, `#11`, `#22`, `#28`)**:
  - Split `pl-analytics-ai` and `pl-analytics-export` into **Go** (`huma/v2`, `grpc-go`, `excelize/v2`) to isolate LLM/OOM risk from deterministic Rust analytics.
  - Rewrote `sessions`, `program`, `competition`, `glossary` (+ Go `glossary-catalog` Lambda + dedicated `if-powerlifting-glossary` table), `profile`, `calculations`, `federation`, `goals`, `performance`, `weight_log`, `lift_profiles`, `export`, `templates`, and `prompt-cache-api` in **Go** (distroless non-root images, `GOMEMLIMIT` under 128Mi).
- **Domain simplifications**:
  - Retired `budget` domain (`PR #14`), folded authored notes into private log notes.
  - Removed DynamoDB copy-on-write program versioning (`program#vNNN` → `program#current.ref_sk` in-place saves, `2026-11-24`).
  - Moved AI report payloads from DynamoDB to S3 + Valkey pointers (`2026-11-14`), replaced manual `CACHE_SCHEMA_VERSION` with `BUILD_ID` startup sweep.
  - Reverted prescriptive `DriversTable` back to pure Exercise ROI correlation table (`2026-11-13` → `2026-11-14`).

### Explored / Alternatives Tried
- Central authorization service / waypoint external authorizer (rejected in `ADR 0006`) vs native Istio Ambient SPIFFE policies + service-level PyCasbin/access checks.
- Keeping Python microservices vs rewriting heavy compute in Rust and CRUD/API services in Go.
- Prescriptive AI-like `DriversTable` in deterministic analytics vs raw statistical correlation table.

### What Worked
- Rust for heavy compute (`analytics`, `rankings`, `imports`) + Go distroless services under 128Mi RAM dramatically reduced cluster memory pressure.
- Splitting `pl-analytics-ai` from `pl-analytics` isolated AI memory spikes from deterministic analytics.
- Istio Ambient (`ztunnel` + waypoint) removed per-pod Envoy sidecar overhead while giving STRICT mTLS + SPIFFE enforcement.
- Deleting program versioning and `budget` simplified state management.

### What Didn't Work / Retired
- Shared Python runtime across 15+ services (too heavy for 32 GiB node; removed in `PR #36`, leaving only `pl-videos` and `pl-coach-discord` in Python).
- Direct Discord Passport auth + `pl-security` middleware.
- `DriversTable` prescriptive rules (reverted 1 day later).

### My Notes (Fill In)
- **Why I split Rust vs Go and how the rewrite felt:** _fill in_
- **What worked best with Istio Ambient & Authentik-only:** _fill in_
- **What surprised me or broke during the migration:** _fill in_

---

## Era 5 — Dapr Durable Assistant, Signed Job Identity & Workload Identity (2026-11-15 → 2026-11-25)

### Anchors
- `2026-11-15` → `2026-11-25`
- ADRs: `ADR 0007` (Dapr Durable Assistant), `ADR 0008` (Signed ES256 Job Identity), `ADR 0009` (Supplements Own Store), `ADR 0010` (AWS Workload Identity & Network Hardening)
- PRs: `#15`, `#25`, `#47`

### Architectural Changes & What Was Built
- **Dapr durable `pl-assistant` (`ADR 0007`, `PR #15`)**: replaced single-replica RWO SQLite `pl-coach` with stateless 3–4 replica Go `pl-assistant` on **`durabletask-go` + Dapr 1.18** backed by CNPG `assistant-postgres` (pgvector). Every turn, tool call, subagent, and approval wait is a durable checkpointed workflow.
- **ADR 0007 internal simplifications (`2026-11-16`)**:
  - Dropped the Luna classification gate (`Decide`) in favor of direct coordinator delegation to complexity tiers (`pl-responder-fast`, `pl-standard`, `pl-strong`) + `escalate_from`.
  - Replaced pgvector conversation snippet retrieval with deterministic last-5-turn loading + `read_conversation_history` tool.
- **Signed ES256 job JWTs & propose-only writes (`ADR 0008`)**: per-call short-lived ES256 JWTs minted from live Profile `access_context` and forwarded via LiteLLM MCP (`x-mcp-{alias}-authorization`); all persistent mutations forced through `propose_change` (schema validation + structured diff + human approval + version re-check + idempotency key).
- **Supplements store split (`ADR 0009`)**: moved `supplements` and `supplement_phases` to dedicated `if-supplements` DynamoDB table.
- **Reference PDF RAG v1 (`2026-11-18`)**: added private supplement guides & federation rulebooks via S3 polling + pgvector + `reference-litellm` ZDR proxy.
- **AWS Workload Identity (`ADR 0010`, `PR #25`)**: replaced shared static IAM user `powerlifting-pods` with per-ServiceAccount k3s OIDC projected tokens (`sts:AssumeRoleWithWebIdentity`, `nolift-<sa>`) + opt-in `NetworkPolicy` canary.
- **Retired `pl-coach` completely (`2026-11-28` `PR #47`)**.

### Explored / Alternatives Tried
- Python `dapr-agents` vs Go `durabletask-go` directly.
- Dapr 1.16 / 1.17.3 (hit `CompleteWorkflowTask` failures) vs Dapr 1.18.
- Pre-turn classifier model (`Decide`) vs direct coordinator + explicit escalation tiers.
- Semantic conversation snippet RAG vs deterministic 5-turn window + explicit history tool.

### What Worked
- Dapr 1.18 + `durabletask-go` made long-lived `propose_change` human approvals survive restarts and multi-replica scaling.
- ES256 per-call job tokens + service-side RBAC prevented prompt-driven scope widening.
- Dropping both the pre-turn classifier and conversation snippet embeddings improved reliability and cut latency.
- k3s OIDC projected tokens eliminated static AWS IAM keys in cluster secrets.

### What Didn't Work / Retired
- `pl-coach` single-replica SQLite RWO PVC (could not resume on crash/OOM).
- Dapr 1.16 / 1.17.3 workflow runtime bugs.
- 4x redundant S3/PDF ingestion inside every `pl-assistant` replica + separate `reference-litellm` proxy (later retired in `ADR 0023`).
- Legacy `DomainJob` / `needs_inference` / `domain_resume` continuation loop kept from `pl-coach` (later retired in `ADR 0023`).

### My Notes (Fill In)
- **What worked with Dapr durable workflows & ES256 job tokens:** _fill in_
- **What didn't work (Dapr versions, classifier, conversation embeddings):** _fill in_

---

## Era 6 — Argo CD GitOps, Spot Workers, Security Audits & Analytics/Export Overhaul (2026-11-25 → 2026-12-05)

### Anchors
- `2026-11-25` → `2026-12-05`
- ADRs: `ADR 0011`–`ADR 0021`
- PRs: `#44`, `#47`, `#50`, `#53`, `#54`, `#56`, `#57`, `#58`, `#60`–`#82`

### Architectural Changes & What Was Built
- **Argo CD GitOps + EC2 Spot Workers (`ADR 0011`, `PR #44`, `#47`, `#68`, `#77`, `#79`, `#82`)**:
  - Plain public YAML manifests in `deploy/argocd/`; Terraform injects private domains, account IDs, ECR digests, and IAM role ARNs via native `spec.source.kustomize.patches` (no custom CMP plugin) + Argo Image Updater.
  - Added AWS EC2 Spot workers (`m6a/m6i/m5a/m5/m7i.large`) behind ARM64 `fck-nat` joining home k3s over Tailscale (`flannel-iface: tailscale0`) with `aws-node-termination-handler`, `node-reaper`, and scheduled ASG sleep/wake (`PR #64`).
  - Added CI path filtering (`PR #77`) to build/test only affected services.
- **KEDA Scale-to-Zero & Startup Readiness (`2026-12-01`–`06`, `PR #74`, `#75`, `#78`, `#80`)**:
  - Added KEDA `ScaledObject` + `nolift-idle-gate` for domain services; removed hardcoded LLM HTTP timeouts (`PR #74`, `#75`), made template evaluation async (`PR #78`), fixed deploy-recovery availability (`PR #80`), and moved monitoring images off Docker Hub to Chainguard/Public ECR (`PR #72`, `#73`).
- **Security & Cluster Hardening (`ADR 0012`, `ADR 0014`, `PR #50`, `#57`, `#66`, `#69`, `#70`)**:
  - Remediated 118 Dependabot alerts (`PR #50`), added Trivy + CodeQL scanning, fixed Authentik bootstrap token stdout leak, moved Discord bot tokens to SSM `SecureString`, enforced Express JWT `exp`, gated `tonic_reflection`, retired static `powerlifting-pods` IAM user.
  - Audited an automated `SECURITY-REVIEW.md` (`ADR 0014`) and rejected ~half of its P0/P1 findings as hallucinations or app-breaking after live verification.
- **Empirical Analytics Calibration (`ADR 0015`, `PR #58`, `#60`, `#61`, `#63`)**:
  - Backtested Rust analytics against `n = 442` sessions / `121` active weeks and fixed 8 production formula bugs (`NEW-1`–`NEW-8`: 1-rep single truncation, half-RPE rounding, block-starved landmarks/FI, `0.5` missing-input penalty, `sets_data` flattening, ascending MRV scan, cross-lift performance crash, window mismatch causing contradictory TSB + FI alerts).
  - Added dual RTS/Helms 0.5-RPE tables, Theil-Sen slopes (dropping extreme decoupling `38.5% → 1.8%`), ANSUR II baselines, `exclude_from_calibration`, DOTS carry-forward, and Valkey HA state for `pl-analytics-ai`.
- **Custom Formulas, Pure-Go PDF & Public SSR (`ADR 0013`, `ADR 0016`–`0021`)**:
  - `ADR 0013` (`PR #56`): Lightweight Node HTTP prerenderer for `/`, `/about`, and live public `/profiles/:nickname` via `oauth2-proxy:4180` (no Next.js/Playwright bloat).
  - `ADR 0017` (`PR #53`): Declarative `FrameSpec` v1 JSON executed in a zero-IAM **Rust AWS Lambda** (`pl-custom-frame-runner`, `$0/mo`).
  - `ADR 0018` (`PR #54`): Zero-dependency pure-Go PDF 1.4 renderer (`src/services/pdfdoc`) shared by `pl-export` and `pl-analytics-export`.
  - `ADR 0020`: Factual public landing page + self-service Authentik enrollment (`GET /api/auth/signup` + `meta_launch_url`).
  - Proposed / future: `ADR 0016` (CDC/Spark pipeline — unimplemented, §2.2 superseded by `ADR 0024`), `ADR 0019` (AI-compiled structured export designer), `ADR 0021` (replace NGINX Gateway Fabric edge with Istio Ingress Gateway).

### Explored / Alternatives Tried
- Argo CD custom CMP plugin vs Terraform native Kustomize patches.
- gVisor / Kata / Sysbox (rejected in `ADR 0012`) vs Restricted PSS + Falco eBPF.
- Playwright / WeasyPrint / `jsPDF` / `gofpdf` vs pure-Go `pdfdoc`.
- Arbitrary Python execution in k8s pods vs declarative `FrameSpec` JSON in a zero-IAM Rust Lambda.
- Full React SSR / Next.js vs thin Node HTML prerenderer.
- Blindly applying AI security & formula audit briefs vs live cluster + backtest verification.

### What Worked
- Inverting Argo CD secret flow (plain Git manifests + Terraform Kustomize patches) made GitOps stick on attempt #2.
- Backtesting analytics against real training logs (`n = 442` sessions) caught 8 bugs that prose/LLM reviews missed completely.
- Verifying security findings against live code/cluster/AWS IAM prevented breaking public profiles, LiteLLM auth, and IAM wildcards.
- Pure-Go `pdfdoc` and zero-IAM Rust Lambda kept images tiny and costs near `$0/mo`.

### What Didn't Work / Retired
- Hardcoded HTTP timeouts on LLM-backed domain services (broke large imports and template evaluations).
- Docker Hub monitoring images (rate limits → moved to Public ECR / Chainguard).
- Unaudited AI review reports (`SECURITY-REVIEW.md` and `nolift-review-brief.md` had major hallucinations/blind spots).
- Adding `readOnlyRootFilesystem: true` in `PR #79` without `HOME=/tmp` on `ecr-token-refresher` (silently broke ECR token refresh 12h later → cluster-wide `ImagePullBackOff`).

### My Notes (Fill In)
- **What I learned from Argo CD attempt #2, Spot workers & KEDA:** _fill in_
- **What the ADR 0014 & ADR 0015 audits taught me about trusting AI reviews:** _fill in_
- **What worked vs what caused operational pain:** _fill in_

---

## Era 7 — Native Mobile Portal, LiteLLM Platform Consolidation & SageMaker ML (2026-12-05 → 2026-12-07)

### Anchors
- `2026-12-05` → `2026-12-07`
- ADRs: `ADR 0022` (Native Mobile Portal), `ADR 0023` (LiteLLM Consolidation), `ADR 0024` (SageMaker `P(make)` ML)
- PRs / commits: `#83`–`#88`, `feat/litellm-platform-completion` (`11fff763`)

### Architectural Changes & What Was Built
- **Native Mobile Portal (`ADR 0022`, `PR #83`–`#87`)**:
  - Built `src/mobile/` on Expo SDK 58 + Expo Router (`NativeTabs`) + **`@expo/ui`** (SwiftUI / Jetpack Compose) + `expo-glass-effect` (iOS Liquid Glass), native charts, SQLite offline outbox, and native Authentik PKCE S256 OIDC client (`PR #84`/`#85` removed invalid custom-scheme `meta_launch_url`).
  - Closed early parity/UI gaps (`2026-12-05-adr-0022-scope-gaps.md`, `PR #86`): replaced RN `Modal` wireframes with `@expo/ui` `BottomSheet`/`List`/`Picker` and wired read-only public profile Sessions/Analysis via `X-Selected-Athlete-Pk`.
- **LiteLLM Platform Consolidation (`ADR 0023`, `PR #87`, `PR #88`)**:
  - Consolidated `reference-litellm` into a single 2-replica HA `litellm` Deployment (unmounting unused RWO `litellm-chatgpt-token` PVC).
  - Replaced scattered inline prompts (6 services, 4 formats) with 22 Git-managed Jinja2 `.prompt` files (`prompts/*.prompt`, `prompt_integration: "dotprompt"`, `ignore_prompt_manager_model: true`).
  - Retired `DomainJob` / `needs_inference` / `domain_resume` continuation protocol — 5 AI domain services call LiteLLM `/v1/responses` directly with scoped virtual keys.
  - Retired `pl-prompt-cache` (Qdrant), `pl-prompt-cache-mcp`, `pl-prompt-cache-api` (Go), and standalone `OPENAI_API_KEY`; upgraded `pl-valkey` to `public.ecr.aws/valkey/valkey-bundle` for native LiteLLM `redis-semantic` caching.
  - Moved pre-call injection/length/risk guards from Go (`guard.go`/`security.go`) to LiteLLM `/apply_guardrail` (`litellm_content_filter` + `decision_model`, `default_on: false`).
  - Provisioned AWS **S3 Vectors** (`ca-central-1`) + standalone `reference-ingest` CronJob; removed 4x redundant S3/pgvector polling and S3 IAM permissions from `pl-assistant`.
- **LiteLLM Rollout Unblock & Platform Completion (`2026-12-07` `11fff763` on `feat/litellm-platform-completion`)**:
  - **Fixed CI rollout blocker**: added `kubernetes_persistent_volume_claim_v1.litellm` to `terraform/k8s/app/removed.tf` (`destroy = false`) so Terraform stops hanging on `litellm-chatgpt-token` while mounted by pre-ADR-0023 `litellm`.
  - **Fixed `ecr-token-refresher` (`HOME=/tmp`, `TMPDIR=/tmp`)**: resolved `botocore` `PermissionError` on `readOnlyRootFilesystem: true` that expired `ecr-registry` and put app pods in `ImagePullBackOff`.
  - **Auto-enabled ADR 0023 cache & guardrails defaults** in `litellm.tf` when `pl-embed`/`pl-light` exist (no longer silently `false` if omitted from SSM `k8s-tfvars`).
  - **Added Platform Skills (`skills/powerlifting-stats/SKILL.md`, `skills/powerlifting-math/SKILL.md`)** + `litellm-skills` ConfigMap + `litellm-keys` sync to both `/claude-code/plugins` (LiteLLM `/skills` UI) and `/v1/skills?custom_llm_provider=litellm_proxy` (`litellm_skills` callback, `public_skills_index: false`), plus exposed 4 missing `pl-calculations` MCP tools (`lb_to_kg`, `kg_to_lb`, `ipf_weight_classes`, `days_until`) in `catalog.go`.
  - **Added Vector Store UI registration (`vector_store_registry`)** for `powerlifting-reference` + least-privilege read-only `s3vectors` IRSA (`nolift-litellm`) + egress rule.
  - **Added Access Groups**: `model_info.access_groups`, `mcp_servers.*.access_groups`, and 7 Unified Access Groups (`/v1/access_group`: `nolift-assistant`, `nolift-analytics-ai`, `nolift-glossary`, `nolift-imports`, `nolift-lift-profile`, `nolift-templates`, `nolift-reference-ingest`) attached to virtual keys via `access_group_ids`.
  - **Added OSS Advanced Logging & Metrics**: `store_prompts_in_spend_logs: true` (ZDR `pl-reference*` redacted via `turn_off_message_logging: true`), `callbacks: ["prometheus", "litellm_skills"]`, Prometheus `/metrics` scraping + NetworkPolicy ingress.
- **SageMaker `P(make)` ML (`ADR 0024`, `PR #87`, Accepted)**:
  - Superseded `ADR 0016 §2.2` (EMR Spark) with AWS SageMaker Pipelines (Spot Processing + Managed Spot XGBoost + Isotonic/Platt calibration + Model Registry manual approval) + SageMaker Serverless Inference (`$0/mo` idle) called via `pl-analytics` (`predict_attempt_success` + 24h Valkey cache).
  - Explicitly kept deterministic PRR calibration instead of per-athlete GBDT (only ~2–15 meets/lifter → overfitting risk).

### Explored / Alternatives Tried
- LiteLLM `s3_vectors` proxy search/ingest vs direct AWS SigV4 S3 Vectors (live audit of `v1.108.8` proved LiteLLM didn't forward metadata filters or store custom metadata on `/v1/rag/ingest` → hybrid: `vector_store_registry` for UI visibility, direct SigV4 for filtered queries & ingestion).
- LiteLLM Auto-Router & `store_audit_logs` (verified Enterprise-gated in `v1.108.8` → skipped) vs 100% OSS features (`dotprompt`, `litellm_content_filter`, `decision_model`, `redis-semantic`, `/v1/access_group`, `/claude-code/plugins`, `/v1/skills`, `store_prompts_in_spend_logs`, `prometheus`).
- LiteLLM `otel`/`s3_v2` callbacks on ZDR routes (live audit proved async failure path does not redact per-model `turn_off_message_logging` → kept `prometheus` + DB spend logs with redaction instead).
- EMR Serverless Spark vs SageMaker Pipelines + Serverless Inference for `P(make)`.

### What Worked
- Auditing live container source code (`litellm:v1.108.8`) before finalizing config caught exact OSS vs Enterprise boundaries, ZDR redaction edge cases, and `s3_vectors` filter gaps.
- Consolidating 4 deployments (`reference-litellm`, `pl-prompt-cache*`) + scattered prompts + `DomainJob` onto single HA LiteLLM + Valkey + S3 Vectors significantly reduced operational surface.
- Keeping deterministic math/stats in Rust/Go MCP tools while encoding domain interpretation rules in LiteLLM Skills (`powerlifting-stats`, `powerlifting-math`).

### What Didn't Work / Gotchas Caught
- Removing a Terraform-managed PVC (`litellm-chatgpt-token`) without a `removed { lifecycle { destroy = false } }` block deadlocked CI `kubernetes-apply` because `terraform/k8s/app` runs before `terraform/k8s/argocd` unmounts it.
- Defaulting new Terraform feature toggles (`litellm_cache.enabled`, `litellm_guardrails.enabled`) to `false` left them silently disabled until SSM `k8s-tfvars` was manually updated.
- Forgetting `prompts/**` and `skills/**` in CI `on.push.paths` and `image-filters.yml` would have skipped reconciliation on prompt/skill edits.
- Unrelated live monitoring regressions spotted in `monitoring` namespace (`bug.md`: `otel-collector` deprecated `resource_to_telemetry_conversion`, `loki` WAL non-sequential segments).

### My Notes (Fill In)
- **What I learned building the native Expo mobile app (`ADR 0022`):** _fill in_
- **What worked & what frustrated me with LiteLLM consolidation (`ADR 0023`):** _fill in_
- **How I think about deterministic math vs ML (`ADR 0024`) vs LLM skills:** _fill in_

---

## Cross-Cutting Evolution Summary (Quick Reference)

| Dimension | Early Prototype (Jan–Jun 2026) | Mid Architecture (Jul–Nov 2026) | Current State (Dec 2026) |
|---|---|---|---|
| **Agent Harness** | n8n → TS loop → LangGraph → OpenHands → OpenCode | Persistent native Codex threads (`pl-coach`) + `DomainJob` | Go `pl-assistant` on Dapr 1.18 durable workflows + direct LiteLLM `/v1/responses` for domain services |
| **Routing / Orchestration** | 16-flow taxonomy + weighted scoring router + planner files | `specialists.py` (54 YAML specs) + Luna classifier | Direct coordinator + explicit complexity tiers + `escalate_from` + `propose_change` HITL |
| **Compute & Languages** | TS monolith → Python FastAPI → ~95 Fission nano-functions | Python domain services → Rust (`analytics`, `rankings`, `imports`) + Go (`sessions`..`templates`) | 3 Rust services + Rust Frame Lambda + ~15 Go distroless services (<128Mi) + 2 Python (`videos`, `coach-discord`) |
| **Auth & Mesh** | Direct Discord Passport + Valkey sessions + signed principals | Authentik OIDC + OAuth2 Proxy + Istio Ambient (`ztunnel` + waypoint) + ES256 job JWTs | Same + k3s OIDC AWS Workload Identity (zero static IAM keys) + mobile PKCE OIDC |
| **Prompts, KB & Caching** | Inline prompts + ChromaDB/LanceDB + Qdrant/Go semantic cache + `reference-litellm` + 4x S3/pgvector polling | Separate `litellm` + `reference-litellm` + `pl-prompt-cache*` | Single HA LiteLLM (`dotprompt`, `/apply_guardrail`, `valkey-bundle` `redis-semantic`, Skills, Unified Access Groups, Spend Logs + Prometheus) + AWS S3 Vectors + `reference-ingest` CronJob |
| **Deployment & Infra** | Docker Compose → manual Terraform apply → Argo CD attempt #1 (7 days) | Single k3s node (101% mem) → Argo CD + Terraform Kustomize patches + EC2 Spot workers over Tailscale | Same + KEDA scale-to-zero (`idle-gate`) + path-filtered CI + `removed.tf` safe PVC handoffs |
| **Analytics & ML** | Unaudited formulas + inline LLM prompts | Backtested Rust engine (`ADR 0015`, 8 bugs fixed) + pure-Go PDF + Rust FrameSpec Lambda | Same + calibrated SageMaker `P(make)` Serverless ML (`ADR 0024`) + `powerlifting-stats` & `powerlifting-math` LiteLLM Skills |
| **Clients** | Discord bot + basic Vite SPA | PWA + Node public SSR prerenderer (`ADR 0013`) + self-service signup (`ADR 0020`) | Web SPA/SSR + Discord bot + native Expo SDK 58 / `@expo/ui` mobile app (`ADR 0022`) |

---

## Personal Takeaways (Fill In)
- **Top 3 architectural decisions I'd make again:**
  - _fill in_
  - _fill in_
  - _fill in_
- **Top 3 dead ends / things I'd skip next time:**
  - _fill in_
  - _fill in_
  - _fill in_
- **Biggest surprise from running everything live on my own cluster:**
  - _fill in_
