# CLAUDE.md

Behavior rules for Claude Code in this repo. **Architecture, package structure, runtime environments, naming conventions, and the openspec conventions all live in `openspec/project.md`** — do not duplicate them here. This file only governs Claude's behavior, workflow, Hard Rules, and common commands. If the architecture isn't clear before you start, read `openspec/project.md` first.

---

## Session Start Checklist

At the start of every new session:

1. Ensure `tasks/lessons.md` and `tasks/todo.md` exist. If missing, create each with a title line + a one-line subtitle.
2. Read `tasks/lessons.md` — known pitfalls accumulated from past corrections.
3. Read `tasks/todo.md` — pending cross-change items and deferred features.
4. Read `openspec/project.md` — project purpose, repo structure, tech stack, and the guide to `openspec/project/`.
5. If working on a feature: check `openspec/changes/` for any active (non-archived) change and read its `tasks.md`.

---

## Critical Rules

- **Do not over-engineer**: implement only what's asked — no extra endpoints, entities, or config. When in doubt, do less.
- **Reuse before creating**: search `src/main/java/com/alantsai/ticketrush/` for an existing policy / port / adapter / mapper before writing a new one.
- **Verify the schema before modifying queries**: check `src/main/resources/db/migration/` before assuming a column exists.
- **This is a learning project.** Half its purpose is for the user to learn Java and concurrency. See "AI Development Workflow" — code alone is not a deliverable here.

---

## Hard Rules

Split by **how each rule is enforced**. The machine-enforced ones are caught by `./mvnw test` (ArchUnit) or `./mvnw verify` (Testcontainers) — they carry their reasoning because on this project the reasoning *is* the lesson, not just the rule. **The self-discipline ones are where your attention actually matters**: nothing will catch them, and more than half of them are about how to measure rather than how to code.

### Machine-enforced — violating these fails `./mvnw test` / `./mvnw verify`

- 🚫 **Never put a framework annotation in `domain/`** — no Spring, JPA, or Jackson annotations. The domain must know nothing about which lock strategy is in use; that is what makes "four strategies, zero domain changes" true. 〔**測試**〕
- 🚫 **Never inject `PurchaseTicketUseCase` directly — including via `@Qualifier` or `@Primary`.** Access is only through `PurchaseFacade`'s `Map<String, PurchaseTicketUseCase>`. A plain single injection already fails at startup with `NoUniqueBeanDefinitionException`, so that is not what this rule is for — **it exists to stop someone making it "work" with a qualifier**, which silently binds that class to one strategy and destroys the "one API, four implementations" premise with no error message. 〔**測試**〕
- 🚫 **Never put `@Transactional` on a controller or a repository** — it belongs on application services only. On a controller it drags HTTP handling into the transaction; on a repository it cannot span multiple repositories atomically. 〔**測試**〕
- 🚫 **Never call a `@Transactional` method from inside the same class** — self-invocation bypasses the AOP proxy and the transaction silently does not apply. This is the single most common Spring mistake. It was self-discipline only until the optimistic-lock layer, where `transactionalMethodsAreNeverSelfInvoked` (a custom ArchUnit condition that walks the call graph) turned it into a check. 〔**測試**〕
- 🚫 **Never put `@Transactional` on the class that holds a retry loop** — the connection stays checked out for the entire loop. Under 1000 concurrent requests with a pool of 50, a retry storm drains the pool and what you measure becomes "waiting for a connection" rather than "retrying"; the pessimistic layer already proved those two are indistinguishable on a latency chart. The loop and the single attempt must be separate beans. 〔**測試**〕
- 🚫 **Never restore cached stock while the order stream still has a backlog** — a backlog entry is a deduction that is still on its way to becoming an order. Restoring it and then having the message land anyway is a double count, i.e. overselling. "Backlog" means both `XPENDING` **and** undelivered entries: `XPENDING` only counts messages already handed to a consumer, so a lagging consumer produces moments where pending is 0 while hundreds of entries still sit in the stream. Reconciliation is deliberately biased: **missing a restore costs a few unsold tickets, a wrong restore costs correctness.** 〔**測試**〕
- 🚫 **Never restore cached stock with `SET`** — `INCRBY`/`DECRBY` keep a key's TTL, `SET` clears it. Rewriting a restore as "read, compute, write back" looks entirely reasonable and silently drops the expiry, after which `purchased:{event}:{user}` accumulates forever with no test failing and no error logged. Restores are always incremental. 〔**測試**〕
- 🚫 **Never treat a duplicate-key violation as a persistence failure in the stream consumer** — it means the message was already persisted, so the ticket is sold. Compensating for it hands that stock back while the order stays in the database. The crash window between compensating and acking cannot be closed, so the idempotency key is what makes redelivery harmless; that is the whole reason `uq_purchase_order_idempotency_key` exists. 〔**測試**〕
- 🚫 **Never let a JPA entity leak out of `adapter/out/persistence/`** — domain models and `XxxJpaEntity` are separate types joined by a mapper. 〔**測試**〕
- 🚫 **Never use `@CrossOrigin` on a controller** — CORS is configured once in `WebConfig`. 〔**測試**〕
- 🚫 **Never use H2 in tests** — H2's locking behaviour differs from PostgreSQL, so green tests would coexist with an overselling production system. All integration tests run against Testcontainers with `postgres:17` / `redis:7`, matching `~/dev-databases`. 〔**測試**〕

### Self-discipline — nothing catches these

- 🚫 **Never rely on `synchronized` to make a `@Transactional` method concurrency-safe** — the lock is narrower than the transaction. `@Transactional` is an AOP proxy: the commit happens *after* the method returns, so the next thread enters the synchronized block before the previous transaction is visible. Measured on this project: adding `synchronized` to the no-lock strategy still oversold 47 tickets. 〔**自律**〕
- 🚫 **Never run concurrency tests against the shared `~/dev-databases`** — its `max_connections` is the default 100; the pessimistic-lock strategy will exhaust it and take down every other project on port 5432. Concurrency always goes through Testcontainers. 〔**自律**〕
- 🚫 **Never modify a Flyway migration that has already been applied** — the checksum will mismatch and startup fails. Add a new migration instead. 〔**自律**〕
- 🚫 **Never report a throughput number without its spread** — a single measurement carries no reliability information, and this project has measured 52% spread on the same configuration. `run-load-test.sh` always prints each run, the median and the range; quote all three. Two numbers whose gap is smaller than the noisier one's range do not support a conclusion — say "the data cannot tell them apart" rather than picking the favourable run. Keep the range formula fixed at `(max-min)/median`: switching the denominator to `min` turns 52% into 72% and would let any fix look effective. 〔**自律**〕
- 🚫 **Never compare groups that were measured one-after-another** — "measure group A three times, then group B three times" concentrates each group's samples in one stretch of the timeline, so any environmental drift becomes a **bias that favours specific groups** rather than noise shared by all, and bias cannot be removed by measuring more times. Comparison data comes from `k6/run-comparison-matrix.sh` — one round covers every group, rounds rotate the order, and the batch carries its own drift verdict. Measured on this project: the virtual-thread groups' spread was 20.6%–53.1% when they all ran after the platform groups, and 4.0%–7.7% once interleaved — **the "virtual threads are more variable" reading was an artefact of position, not a property of the thread model.** 〔**自律**〕
- 🚫 **Never treat a single batch's conclusion as established** — the spread rule ("gap must exceed the noisier range") guards against noise *within* a batch; it says nothing about whether the same batch would come out the same way tomorrow. Measured on this project: one change concluded a difference was real (gap 9.02% against a 4.92% range); the very next change re-measured the same two configurations and could not distinguish them at all (gap 1.42% against a 7.75% range). **Both batches passed every acceptance check.** Before a number becomes a claim, either reproduce it or say plainly that it rests on one batch. And when a quantity drifts with the machine's speed, prefer a ratio against something that drifts with it — on this project the absolute figure moved 11% between batches while the ratio moved 2%. 〔**自律**〕
- 🚫 **Never fold two things into one number when they need different fixes** — a combined figure looks authoritative and quietly removes the distinction that tells you what to do. This project has hit it three times in four changes: combined CPU could not separate app work from kernel scheduling (the combined figure supported no conclusion; splitting user/system did); a combined throttle count blamed the app when postgres was the one hitting its quota, and an entire change was designed on that wrong premise; a combined connection-pool time would have said "add connections" when the group that waited longest was the *fastest* — throughput tracked how long a connection was **held**, not how long it was **waited for**. Aggregate for a verdict if you like, but **diagnostics must stay split**, because the split is the part that names the fix. 〔**自律**〕
- 🚫 **Never attribute a performance difference to a mechanism without a measurement of that mechanism** — naming a cause ("the requests are queueing at the row lock", "the extra threads cost more") requires evidence beyond throughput, because **throughput is the outcome, not the mechanism**. Two configurations can have the same throughput at twice the CPU, or the same CPU at twice the throughput; one means work is being wasted and the other means work is waiting, and **on a throughput chart they are identical**. When CPU is the evidence, split user from system time — thread creation, switching and scheduling are kernel work, and the combined figure cannot separate "the app did more" from "the kernel worked harder". Measured on this project: raising the platform admission limit cost 17.2% more system time per request while the database's per-request cost was indistinguishable — the combined CPU figure supported no conclusion at all. Without such a measurement, write "a possible explanation" and mark it as unverified; **an explanation with no evidence looks exactly like a conclusion.** 〔**自律**〕
- 🚫 **Never report a performance number without its measurement conditions** — strategy, thread model (platform / virtual), **the request admission limit**, container CPU and memory limits **for every container in the path — the app is rarely the one that saturates**, `max_connections`, k6 VU count and duration, and **that the host carried no other workload**. Measured on this project: one unrelated MSSQL container started eight hours earlier, plus swap at 81%, dropped throughput from 7300 to 5800 req/s and degraded two consecutive batches — and no guard caught it, because every guard watches the system under test rather than the machine under it. The admission limit is listed separately from the thread model on purpose: the thread model says *what kind of thread*, not *how many requests are let in at once*, and it is the latter that decides how many requests contend for the connection pool and the locked row. Measured on this project: platform threads were implicitly capped at Tomcat's default of 200 while virtual threads had no such cap — a difference that sat in every comparison for five changes without appearing in any conditions table. A number without conditions cannot be compared to another, which makes it worthless in a project whose entire output is comparison. 〔**自律**〕
- 🚫 **Never delete or "fix" the overselling test in the no-lock strategy** — it is meant to be red. It is the evidence that the problem is real, and it is the opening figure of the README. 〔**自律**〕
- 🚫 **Never run `./mvnw spring-boot:run` on your own** — the user starts the app for verification. 〔**自律**〕
- 🚫 **Never modify `.env`** — that's the user's local config; only edit `.env.example`. 〔**自律**〕

---

## Documentation Languages

| File / location            | Language                 |
| -------------------------- | ------------------------ |
| `CLAUDE.md` (this file)    | **English**              |
| `README.md`                | Traditional Chinese      |
| `openspec/project.md`      | Traditional Chinese      |
| `openspec/project/**/*.md` | Traditional Chinese      |
| `openspec/changes/**/*.md` | Traditional Chinese      |
| `openspec/specs/**/*.md`   | Traditional Chinese      |
| `tasks/*.md`               | Traditional Chinese      |
| Code comments (all files)  | Traditional Chinese only |

- **Never use Japanese** in any artifact.
- **Never write code comments in English or bilingual** — Traditional Chinese only.
- **The `##` headings in openspec artifacts stay English** — `## Why`, `## What Changes`, `## Capabilities`, `## Impact`, `## Context`, `## Decisions`, `## ADDED Requirements`, `### Requirement:`, `#### Scenario:` are parsed by the openspec CLI. Translating them breaks parsing silently. Everything under those headings is Traditional Chinese.

---

## Code Style

- Every non-trivial method gets a Traditional-Chinese Javadoc comment describing **what it does and why it exists**, written for callers.
- Inline comments explain **why** (non-obvious reasoning, gotchas, lock semantics), not what.
- **No `Impl` suffix** — `PessimisticPurchaseService`, not `PurchaseUseCaseImpl`. The four strategies are distinguished by name; a meaningless suffix defeats that.
- **No `I` prefix on interfaces** — that is a .NET convention. Write `StockRepositoryPort`.
- Prefer constructor injection (final fields), never field injection.
- Use `record` for commands, DTOs, and value objects where mutation is not needed.

---

## AI Development Workflow

Three layers work together:

| Layer       | Tool                                 | Purpose                                                      |
| ----------- | ------------------------------------ | ------------------------------------------------------------ |
| **Memory**  | `tasks/todo.md` + `tasks/lessons.md` | Cross-session deferred items and lessons                     |
| **Spec**    | `openspec/changes/<name>/`           | Per-change proposal / design / specs / tasks                 |
| **Process** | openspec + selected superpowers      | Change management + TDD / verification / debugging discipline |

### How openspec and superpowers divide the work

**Core principle: openspec owns artifacts and state; superpowers owns thinking discipline.**

- **openspec** = the artifact / state machine — the change folder, proposal / design / specs / tasks, progress checkboxes, archive merge-back. It knows where you are, what artifact comes next, and what format it must take.
- **superpowers** = cognitive discipline — how to ask, how to debug, how to confirm done. **It produces no files and owns no state.**

**Rule 1 — superpowers never creates files.** Conclusions go back into openspec's locations: a brainstorming outcome goes to `changes/<name>/design.md`; a systematic-debugging root cause is routed by the table below. Never open a separate plan file or report file — superpowers will want to, and this rule is what stops it.

**Root-cause routing** — not "write every root cause into lessons", that is what bloats it:

| Root cause | Goes to | Accumulates? |
| --- | --- | --- |
| **A** Fixable inside the current change | a task in `tasks.md` (insert as `2b`) | ❌ leaves with the archive |
| **B** Can become a guardrail | an ArchUnit rule in `architecture/` | ❌ the machine remembers it |
| **C** Will be hit again and nothing catches it | `tasks/lessons.md` | ✅ **the only accumulating one — highest bar** |
| **D** One-off (typo, environment, upstream already fixed) | nowhere | ❌ |

Most root causes are A / B / D. **Only C goes into `lessons.md`.** On this project there is a fifth, project-specific route: **"I assumed X, it was actually Y" always goes to `lessons.md`** regardless of the above — that file is the evidence of the learning curve, not just a pitfall list.

**Rule 2 — which explore tool:**

| Situation | Use |
| --- | --- |
| **You don't know what to build** (requirement undefined, several options, needs a human decision) | `superpowers:brainstorming` — one question at a time, decisions via `AskUserQuestion` |
| **You know what to build, not how things look today** (which classes it touches, what the current numbers are) | `openspec-explore` — it runs inside the openspec context and knows what is in `specs/` |

**Rule 3 — skills are conditional, not default.** Even whitelisted skills fire only when their condition holds; do not run the whole set because one "might apply":

| Skill | Fires when | Does not fire |
| --- | --- | --- |
| `brainstorming` | requirement is vague or has several options | requirement is clear → go straight to propose |
| `test-driven-development` | application service / domain logic | scaffolding, config, docs |
| `verification-before-completion` | **unconditional** — before any "done" claim | never skipped |
| `systematic-debugging` | a bug **whose root cause is unclear** | obvious typo / compile error → just fix it |
| `grill-me` *(local skill, not superpowers)* — **mode A** | the user asks, **or** the design converged with no option ever rejected, **or** the plan asserts "X needs no change" without evidence | requirement is clear, single file, behaviour unchanged |
| `grill-me` — **mode B** | **after every strategy layer completes** (see the learning constraint below) | never skipped for a strategy layer |

**Rule 4 — on conflict, the openspec schema wins.** The schema is per-project and is fed in by `openspec instructions` at the moment an artifact is generated; superpowers is global and injected wholesale by a SessionStart hook. When they disagree about format or splitting, follow the schema.

**Rule 5 — the *superpowers* whitelist is four skills** (skills under `.claude/skills/` are this repo's own and are governed by the table above, not by this rule): `brainstorming`, `test-driven-development`, `verification-before-completion`, `systematic-debugging`. **The SessionStart hook injects all 14 — nothing else is used.** Explicitly not used: `using-git-worktrees`, `finishing-a-development-branch`, `requesting-code-review`, `receiving-code-review`, `subagent-driven-development`, `dispatching-parallel-agents`, `writing-plans`, `executing-plans` — planning and execution go through openspec, branching goes through GitFlow.

**Rule 6 — requirements and bugs take different paths.**

- **Vague requirement → ask the user one key question.** Do not guess and implement.
- **Unclear bug → find the root cause yourself** (`systematic-debugging`). Do not push it back to the user, unless you cannot reproduce it — then ask for repro steps.

### The learning constraint — read this before writing code

The user has chosen **AI writes, user reviews**. That is a deliberate trade: it gets the load-test data faster, at the cost of hands-on practice. To keep the review from becoming a rubber stamp, three things are **mandatory**:

1. **Every implementation ships with a decision note, not just code.** Why this isolation level, why the transaction boundary sits here, which alternatives were rejected and at what cost. Without this there is nothing to review — a diff of correct-looking Java teaches nothing.
2. **Run `grill-me` after each strategy layer is complete.** It verifies the user can explain what is in their own repo. Discovering the gap in an interview is too late.
3. **Record "I assumed X, it was actually Y" in `tasks/lessons.md`.** For this project that file is the evidence of the learning curve, not just a pitfall list.

The most valuable part of this project is **interpreting the data**, not producing the code. When a number looks surprising, do not smooth it over — investigate and explain it. That analysis is the part no one else can do for the user, because the data came from their machine.

### Change lifecycle — the exact order

This is the user's established flow. Follow it as written; do not reorder or skip steps.

1. **Branch first** — cut from `develop`. This happens *before* the change folder exists.

   **The branch is named after what it delivers (its PR title), not after a change.** A change is one commit — an independently revertable logical unit. A branch is one PR — an independently mergeable *delivery* unit. **One branch holding N changes is normal, not an exception.**

   ```
   N=1   the change is the whole delivery → the verb prefix becomes the type
         change add-project-skeleton          → branch feat/project-skeleton
         change fix-optimistic-retry-storm    → branch fix/optimistic-retry-storm
   N>1   name the theme; type follows its dominant nature
         → feat/redis-preflight-layer
   too big  split one theme across several PRs
         → feat/redis-preflight-layer-1 / -2
   ```

   `add-` / `improve-` → `feat/`, `fix-` → `fix/`, `refactor-` → `refactor/`, `enforce-` / tooling / config → `chore/`, plus `perf/` and `docs/`.

   Branch names are always **noun phrases** — `feat/project-skeleton`, never `feat/add-project-skeleton`. The verb is already said by the type.

   **No placeholder branch names** (`1`, `2`, `3`). The theme is known before you start. Only genuine exploration justifies a temporary name, and it **must be renamed before the first push** — renaming after a push means `git push origin :old new` plus resetting upstream, and it breaks any open PR link.
2. **Create the change** — `openspec new change "<name>" --schema spec-driven-custom`, then design → proposal → specs → tasks. **The user approves before any code is written.**
3. **Mark it in progress** — record the change name and goal in `tasks/todo.md`.
4. **Implement** — block by block (see Phase 3). Each block must pass the Pre-Change Checklist before moving on, but **do not commit per block**.
5. **Archive** — `openspec-archive-change`: merge the change's `specs/` into `openspec/specs/`, move the folder to `openspec/changes/archive/<YYYY-MM-DD>-<name>/`.
6. **Write lessons** — append to `tasks/lessons.md` **only if a real pitfall was hit**. Nothing hit, nothing written; padding this file destroys its value.
7. **Update todo** — tick the change off, move any deferred items into the deferred section.
8. **Commit — one commit per change.** Implementation, archive, lessons, and todo all go into a single commit. Not one per block, not one per file.
9. **Push** — the user pushes the branch.
10. **Merge on GitHub** — PR into `develop`.

**Only step 8 produces a commit.** Blocks are units of verification, not units of commit — a block going green means "safe to continue", not "time to commit". Never run `git commit` / `git push` yourself — always hand the command to the user.

### Phase 1 — Explore & Design

- Pick `openspec-explore` or `superpowers:brainstorming` per Rule 2.
- **Optional adversarial pass — `grill-me` (mode A)**, after the design takes shape and before `openspec-propose`. It is the mirror of brainstorming: brainstorming grows the idea, grill-me assumes it has a hole and goes looking. **Do not interleave the two** — one diverges, the other probes. It writes nothing; its output is a decision summary that feeds straight into propose.
- Write the approved design to `openspec/changes/<name>/design.md`.

### Phase 2 — Specify

- Use `openspec-propose` → generates `proposal.md`, `specs/`, `tasks.md`.
- **Changes must be created with `--schema spec-driven-custom`.** A missing flag silently falls back to the built-in schema and every project rule stops applying.
- Capability names carry a mandatory prefix: `api-`, `strategy-`, `platform-`, `ui-`. The prefix dictates how the spec is written — see `openspec/project/openspec-conventions.md`.
- `strategy-*` specs must define correctness acceptance, performance metrics, and a comparison against the previous layer. Acceptance conditions must be falsifiable.
- For backend changes, `tasks.md` phases follow: Migration → Domain/Port → Application Service (TDD) → Out Adapter → Controller/DTO → Facade wiring → ArchUnit guardrail → Integration tests → Load test → Verification → Wrap-up.
- The user reviews and approves before any code is written.

### Phase 3 — Implement

- Use `openspec-apply` to work task by task.
- For service / use case implementation use `superpowers:test-driven-development`.
- **Work in blocks**: each block must build and verify independently. Never leave a non-compiling intermediate state. Each block: run the Pre-Change Checklist green → next block. **No commit between blocks** — blocks are units of verification, not units of commit.
- Before marking a task done, use `superpowers:verification-before-completion` — never claim "done" without running the verification command and showing its output.
- **Concurrency tests need reverse verification.** A concurrency test can be permanently green for the wrong reason (e.g. the threads never actually started simultaneously). Deliberately break the production code, watch it turn red, restore, confirm `git status` is clean.

### Phase 4 — Complete

- Use `openspec-archive-change` — merges the change's `specs/` into `openspec/specs/` and moves the folder to `openspec/changes/archive/<YYYY-MM-DD>-<name>/`.
- Move deferred items to `tasks/todo.md`; append new lessons to `tasks/lessons.md`.
- Debug at any phase with `superpowers:systematic-debugging` — find the root cause before fixing.

### Does a bug get its own change?

The test: **if this bug is not fixed, can the current change still claim to be done?**

| Situation | What to do |
| --- | --- |
| No change in progress (found while reading results, user-reported, from a review) | **Open a fix change** |
| In progress, and the bug is inside this change's scope (you just wrote it) | Fold it into the current change, inserted as `2b` in `tasks.md` |
| In progress, but the bug is unrelated to this change | **Open a separate fix change** — folding it in costs the current change its "independently revertable" property |

**Threshold**: if behaviour does not change (typo, comment, formatting), no change is opened — just fix and commit.

**How a fix change writes its spec** — this matters more than whether to open one:

| Nature of the bug | Spec handling |
| --- | --- |
| The spec was clear; the code just didn't do it | No spec change; add the test. `skip_specs: true` is acceptable |
| **The spec never covered this situation (most common)** | Add a `#### Scenario:` to the existing requirement — *that* is the real spec delta |

If the spec were complete and had matching tests, the bug usually would not exist — so **most bugs expose a gap in the spec, not an oversight in the implementation**. A fix change **adds a scenario by default**, so `openspec archive` merges it into the master spec and the same bug cannot come back.

⚠️ **On this project a "bug" is often a measurement artefact, not a code defect.** Before opening a fix change for a surprising number, rule out position bias, an unrelated workload on the host, and a spread wider than the gap — the Hard Rules above say how. Opening a change to "fix" a number that was never real is worse than doing nothing.

### Memory rules

**`tasks/todo.md`** — update when: starting a change (record name + goal), finishing one (verify goals met, move to done), discovering a cross-change side effect (write it immediately), or deferring a feature (record the reason and the condition).

**`tasks/lessons.md`** — append after corrections OR after the user confirms a non-obvious approach worked. **Only real pitfalls belong here** (route C above), **plus every "I assumed X, it was actually Y"** — on this project that file is the evidence of the learning curve. Three things do not belong: restatements of official docs (delete), project conventions and architecture decisions (move to `openspec/project/` — **move first, then delete**), and rules already enforced by an ArchUnit guardrail (delete — if a machine catches it, nobody needs to remember it).

**Pruning trigger and criterion** — "prune periodically" with no trigger means it never happens:

- **Trigger**: check on every archive.
- **The criterion is duplication, not entry count.** An entry earns its place if it is a specific pitfall that nothing else records. Delete only when the same rule already lives in `openspec/project/`, in this CLAUDE.md, or in another entry of the same file — and when it does, keep the canonical copy and leave a pointer rather than dropping the reasoning. **Never cut by headcount** — it destroys knowledge that exists nowhere else.
- **The per-session cost is real, but deletion is the wrong lever.** The Session Start Checklist reads this file every session. When it grows past what is worth loading wholesale, change *how* it is read — scan the `##` topic headings and open only the section relevant to the work at hand — instead of deleting entries that earn their place.

---

## Pre-Change Checklist

After making changes, before suggesting a commit:

1. `./mvnw compile` — fix all compilation errors.
2. `./mvnw spotless:check` — formatting (`spotless:apply` to fix).
3. `./mvnw test` — unit tests **plus the ArchUnit guardrails**.
4. `./mvnw verify` — adds the Testcontainers integration tests. Required whenever persistence, locking, or transaction boundaries changed.
5. If a strategy layer changed: run its k6 scenario and record the numbers **with their measurement conditions** into the change's spec.

Once all pass, suggest a commit message (Traditional Chinese, conventional commits; body as bullets, one change per bullet). Do not run `git commit` yourself.

---

## Commands

```bash
./mvnw spring-boot:run                        # start the app (user runs this; don't run it yourself)
./mvnw compile && ./mvnw test                 # fast loop: compile + unit tests + ArchUnit
./mvnw verify                                 # adds Testcontainers integration tests
docker compose --profile perf up --build      # load-test environment (app + pg + redis + k6, no host ports)
docker exec my-postgres createdb -U postgres ticket_rush_db   # one-time dev DB setup
```

Development uses the shared `~/dev-databases` (PostgreSQL 17 on 5432, Redis 7 on 6379) — this repo does not start its own dev containers. Details in `openspec/project/backend-runtime.md`.

---

## Architecture & Conventions

`openspec/project.md` is the **index** — purpose, repo structure, tech stack, and a table pointing into `openspec/project/`. Read the index first, then open only the file you need:

| File | Covers |
| --- | --- |
| `project/backend-architecture.md` | Hexagonal layout, package structure, why the four strategies live at the in-port, strategy switching, domain/entity separation, naming, the five architectural constraints |
| `project/backend-runtime.md` | Dev / test / load-test environments, when the shared DB is usable, load-test configuration, JVM container resource awareness, Dockerfile, data credibility statement |
| `project/openspec-conventions.md` | Custom schema, capability prefixes (including this project's `strategy-`), `strategy-*` acceptance format, change naming, tasks.md block splitting, writing quality bar |

Don't duplicate any of that here. When in doubt, read `openspec/project.md` first.
