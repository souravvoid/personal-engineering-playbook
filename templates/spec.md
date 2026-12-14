# SPEC — Resource-Constrained MVP (generic template)

**Project:** {PROJECT_NAME}
**Goal:** A complete, reproducible, resource-efficient MVP that runs comfortably on
the developer's machine. Target hardware: {HARDWARE_PROFILE, e.g. 8 GB RAM / integrated GPU}.
Measure available memory before any expensive operation; if headroom is low, reduce
scope rather than the correctness bar.

## 0. Fill-in block (complete before implementation)
- Domain / critical state: {CRITICAL_STATE — e.g. inventory units, queue slots, balances}
- Invariants that must never break: {KEY_INVARIANTS — uniqueness, ownership, non-negativity}
- Stack: {FRAMEWORK}, {ORM}, {VALIDATION}, {DATASTORE}, {CACHE}
- Realtime surface (if any): {REALTIME_FEATURE}
- Test commands: {UNIT_CMD}, {INTEGRATION_CMD}, {LOAD_TOOL}
- Explicitly out of scope: {OUT_OF_SCOPE}

## 1. Resource rules (hard constraints)
- Run exactly ONE application server process. No multiple workers.
- No unnecessary background workers or sidecar services.
- Install only dependencies the MVP actually uses.
- Infrastructure: start only the services required by the core flow (e.g. datastore +
  cache via Docker Compose). Do not introduce {HEAVY_INFRA — queues, search engines,
  container orchestration, distributed task runners} unless requested and justified.
- Do not download or run local AI models.
- Do not launch browsers or frontend dev servers during backend work.
- Keep local seed data small: representative minimum, never bulk datasets.
- Do not repeatedly rebuild images or rerun expensive commands. Check resource usage first.
- Stop services started for testing when finished.

## 2. Data layer
- Size datastore settings for a small local machine: modest buffers, bounded connection
  count (~20–30), connection pooling with sensible limits.
- Use a small, reproducible local dataset and migrations/scripts that recreate it.
- Cache/state store: set an explicit memory ceiling (~128 MB) and an eviction policy.
- Separate durable/critical state from disposable cache data. Critical state keys must
  never be evicted; give them explicit expiration (TTL) and cleanup rules.

## 3. Application
- Use async I/O for datastore and cache clients where the stack supports it.
- Use the mature ORM / validation library already standard for the stack; do not invent
  abstraction layers.
- Keep logging minimal — no per-request noise.
- Bound realtime connections in local tests.
- Do not add a caching layer unless the core correctness tests are green and a measured
  need exists.

## 4. Testing (sequential by default)
1. Unit tests before integration tests.
2. Run tests sequentially; no parallel test workers on constrained machines.
3. Start datastore/cache only when the test phase requires them.
4. Test concurrency with a controlled, bounded workload — deterministic invariants first.
5. Load testing: run {LOAD_TOOL} alone, only when explicitly requested. Ramp gradually:
   50 → 100 → 200 → 500 users; attempt 2,000 only if resources permit.
6. Never trade correctness for a higher throughput number.

## 5. Engineering priorities (strict order)
### Priority 1 — correctness (must be green before anything else)
- Atomic operations on critical state.
- Correct ownership of locks/claims and safe release.
- Datastore uniqueness constraints and transactional writes.
- Idempotency for external effects (e.g. payments, webhooks, side-effecting calls).
- Automated concurrency tests proving the invariants hold.

### Priority 2 — resilience and realtime
- Simulated external integrations.
- Expiration/timeout handling for held or reserved state.
- Failure recovery and retry safety.

### Priority 3 — performance and documentation (opt-in)
- Waiting/backpressure UX if the domain needs it.
- Load benchmarks with recorded numbers.
- Performance/reproducibility documentation.

Do NOT implement lower-priority features while any Priority 1 test fails.

## 6. Workflow
1. `/plan` — architecture, bounded resource budget, and priority-1 invariant list. Get approval.
2. `/tdd` — write a failing concurrency/invariant test, then implement to green.
3. Implement one vertical slice at a time; keep the diff small.
4. `/code-review` — focus on atomicity, ownership, release safety, idempotency.
5. `/verify` — sequential unit + integration tests, then resource check.
6. Commit only after verification passes.
(Omit any command unavailable in your harness; keep the stage.)

## 7. Acceptance criteria
- All Priority 1 tests pass, including automated concurrency tests.
- Invariants in section 0 hold under the controlled concurrent workload.
- Full MVP runs with a single app process and only the minimal services.
- `{UNIT_CMD}` and `{INTEGRATION_CMD}` pass sequentially from a clean checkout.
- Seed/reset script recreates the small local dataset reproducibly.
- If load tests were run, numbers are documented with hardware and ramp profile.

## 8. Scope boundaries — do not
- Add infrastructure beyond section 1.
- Scale up workers, data volume, or test parallelism to chase throughput.
- Build Priority 2/3 features before Priority 1 is green.
- Introduce AI models, browser automation, or frontend dev servers into backend work.
