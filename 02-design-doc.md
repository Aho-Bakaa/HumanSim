# HumanSim: Design Doc v0.2

_Status: draft, 2026-11-27. "HumanSim" is a working name._

---

## 0. Summary

HumanSim is a **local background service** that sits next to a developer and their coding agent. It does five things:

1. **Captures intent** from conversations with the coding agent (and from docs, tickets and PRs): what each component and flow is supposed to do.
2. **Maps the codebase** (graphify plus framework-specific extraction): what exists, how the parts connect, and where user inputs flow.
3. **Generates test cases with a HAZOP-style method**: it finds every user decision point and every assumption the code relies on, then breaks each assumption on purpose with a fixed list of guide words.
4. **Runs those tests in the background** at three levels (component in isolation, between components, end-to-end with Playwright and persona agents), and only on what changed.
5. **Shows the results where the developer already works:**
   - an IDE extension (select code to see it rendered live, stress-tested, with its intent and results)
   - a PR bot (a few short questions, plus findings)
   - an MCP server, so the coding agent sees failures and fixes them in the same session

The target user is anyone shipping code fast with AI coding agents: writing code got faster, and reviewing and testing became the bottleneck (see `03-industry-practice.md`).

---

## 1. The problem, from first principles

Every test is one sentence: **"In this situation, when this happens, this should be the result."** Then you check whether it was.

So a testing system must answer five questions:

| # | Question | Why it fails today |
|---|---|---|
| Q1 | **What exists?** | Only in developers' heads, and AI makes the code change faster than anyone can track |
| Q2 | **What should happen?** | Intent is spread across chats, tickets and people. Tests are written by hand, one at a time. **The hardest problem.** |
| Q3 | **What situations should we try?** | Developers try the happy path. Real users, like the kid from *The Incredibles*, do everything nobody planned for. |
| Q4 | **Did the right thing happen?** | Crashes are easy to spot. Silent failures and "valid but wrong" inputs aren't. |
| Q5 | **What to re-test after a change?** | Everything (slow) or a guess (regressions get missed) |

| Question | HumanSim's answer | Section |
|---|---|---|
| Q1 | Code map, built and updated automatically | §4.2 |
| Q2 | Intent captured from conversations and other sources, confirmed with short questions | §4.1 |
| Q3 | HAZOP generation: decision points × assumptions × guide words, ranked by persona | §4.3 |
| Q4 | Code-based checks against an outcome ladder and invariants, confirmed by replay | §4.3, §4.4 |
| Q5 | Change impact from the map, so only affected tests re-run | §4.2 |

---

## 2. Architecture

```
  Developer ⇄ Coding agent (Claude Code first)
       │ prompts, corrections, plans, edits
       ▼
┌────────────────────────── HumanSim service (local) ─────────────────────────┐
│ COLLECT                                                                      │
│   Conversation watcher   Git watcher   graphify --watch + framework pass     │
│   Docs / tickets / PRs                                                       │
│                       ▼                                                      │
│ UNDERSTAND                                                                   │
│   Intent extractor ──► intent store (sourced, confidence-labeled)            │
│   Code map ──► nodes, edges, input-flow edges, change impact                 │
│                       ▼                                                      │
│ GENERATE                                                                     │
│   HAZOP generator: decision points × assumptions × guide words               │
│   ranked by persona × impact ──► test cases with expected outcomes           │
│                       ▼                                                      │
│ RUN (background, changed parts only, within a budget)                        │
│   L1 component lab │ L2 interaction checks │ L3 end-to-end (Playwright+persona)│
│   detectors ──► replay verifier ──► findings                                 │
└──────────┬──────────────────────────┬──────────────────────────┬────────────┘
           ▼                          ▼                          ▼
     IDE extension                PR bot                    MCP server
  select code → live render,   2–3 questions per PR,   coding agent reads intent
  intent, tests, results       findings                + findings, fixes them
```

**Design principles**
1. **The LLM proposes, code verifies.** No finding is reported without code-level evidence, and it must reproduce on replay.
2. **No LLM in the control plane.** Mapping, scheduling, change impact, detection and replay are deterministic.
3. **Ask humans to confirm, never to write.** Short multiple-choice questions, asked when the person already has the context.
4. **Everything has a source.** Every intent statement and every edge records where it came from and how confident we are. Only confirmed items can drive tests that block a release.
5. **Local first.** Transcripts and code stay on the machine. Teams share only the intent file and findings.
6. **Cheap by default.** Deterministic levels L1 and L2 handle most testing. LLM calls are rare and incremental.

---

## 3. Core concepts

| Concept | Definition | Example |
|---|---|---|
| **Component** | Anything that does work and has a contract: UI component, page, API endpoint, service function, table, job, external integration, LLM call | `ModelConfigForm`, `PUT /api/agents/{id}` |
| **Flow** | A path through components that achieves a user goal | create agent → configure model → chat |
| **Decision point** | A place where the user has control: what they enter, choose, when, in what order, how often, where | the model dropdown, the model-card textarea, the Save button |
| **Assumption** | What a component relies on about a value or action. Found **where the value is used**, not where it's entered. | the agent runtime assumes the model takes and returns text |
| **Guard** | Code that enforces an assumption upstream | a modality check on save |
| **Unguarded assumption** | Relied on but never enforced. **This is where the bugs are.** | no modality check exists |
| **Guide word** | A fixed way to break an assumption (§4.3) | OTHER THAN → an image model |
| **Outcome ladder** | Ranking of how a broken assumption should be handled, best to worst | not offered > blocked early > warned > clear late failure > cryptic failure > silent failure |
| **Intent** | What a component or flow is *supposed* to do, with source and confidence | "block image models on save" (confirmed by dev) |
| **Persona** | Behavior plus a **knowledge profile**. Used to rank tests and pick realistic values. | a beginner who doesn't know what modalities are and copies model names from blogs |

---

## 4. Components

### 4.1 Intent capture (Q2)

**Sources, and how far to trust each**

| Source | Trust | Notes |
|---|---|---|
| Developer's **correction** in a coding-agent chat ("no, don't allow image models") | Highest | An explicit decision |
| Developer's **request** to the coding agent | High | A human said it |
| Answers to HumanSim questions | High (confirmed) | §4.1.4 |
| Agent's plan that the developer approved | Medium | The agent's interpretation |
| PRDs, tickets, README, `CLAUDE.md`, `AGENTS.md`, PR descriptions | Medium | Often stale |
| Existing tests | Medium-high | Intent someone already checked |
| Bug-fix history | High | What should have happened |
| Agent's claim that it's "done, it works" | **Low** | Never verified, and where silent failures hide |
| LLM guess with no source | Proposal only | Never blocks |

#### 4.1.1 Conversation watcher
- **Claude Code first.** Capture through hooks (prompt submitted, tool used, session end) or by reading the local session transcripts.
- **Link intent to code.** The transcript shows that a request was followed by edits to specific files, so each intent statement attaches to the components that changed.
- **Handle messy conversations.** Keep the latest decision on each point. Drop intent whose code was reverted or never committed. Ignore side discussions.
- Extraction runs **once at session end**, on new messages only, with a small model.
- Other CLIs and IDE agents get their own adapters later.

#### 4.1.2 Extraction and reconciliation
1. Extract candidate statements. Each must have a source (file and line, transcript message, ticket ID).
2. Attach each to map nodes.
3. **Detect conflicts** between sources (README "text agents only" vs ticket "any model" vs code that checks neither). A conflict is already a finding and becomes a top-priority question.
4. Fill universal slots from **default rules** (never crash, no duplicates, no silent failures, no cryptic errors). Nobody is asked about these.

#### 4.1.3 Rubric slots

| Component slot | Usually filled by |
|---|---|
| Purpose | conversation, docs, LLM proposal |
| Roles that use it | auth and route code |
| Decision points | code map (automatic) |
| Assumptions | LLM reading how values are used, human review |
| **Policy per broken assumption** (which rung on the ladder) | **human** |
| Business rules | docs, **human** |

| Flow slot | Usually filled by |
|---|---|
| Goal, start state | conversation, docs |
| **Success condition** | **human**, confirmed |
| **Allowed step orders, edits after use** | **human** |
| **Abandon and resume behavior** | **human** |

#### 4.1.4 Questions
- **Ask only where it's uncertain and important.** Rank by risk: money, data and security first.
- **Concrete multiple choice**, with the source conflict shown:
  > ModelConfigForm: a user picks an **image-only model** for a **text agent**. What should happen?
  > ○ Don't offer it ○ Block on save ○ Warn but allow ○ Allow ○ Not sure
- **Show current behavior and ask whether it's intended.** "We tried this, it saved, then the first chat returned a raw 400 error. ○ Correct ○ Bug, it should ___ ○ Don't care." "Correct" becomes a regression test, "Bug" becomes a finding.
- **Ask at the right moment and the right person:**
  - PR opened → developer, at most 3 questions
  - ticket → PM
  - bug fixed → developer ("what should have happened?")
  - test run finished → tester
  - project setup → team lead (a one-off top-20 list)
- **Guard against people clicking "yes" without reading:** show the consequence of each answer, cap the number of questions, and track answers later contradicted by bug reports.

#### 4.1.5 Intent file (versioned in the repo)
```yaml
# .humansim/intent/ModelConfigForm.yaml
component: ModelConfigForm
node_id: ui:frontend/app/agents/ModelConfigForm.tsx#ModelConfigForm
purpose:
  text: "Pick provider and model for an agent"
  source: "claude-session 2026-11-27 msg#14"     # developer request
  status: confirmed
policies:
  modality_mismatch:            {outcome: block_on_save,     status: confirmed, source: "PR #52 Q1"}
  no_tool_support_for_tool_agent: {outcome: warn_and_disable, status: confirmed, source: "PR #52 Q2"}
  context_too_small:            {outcome: warn,              status: proposed,  source: llm}
business_rules:
  - {text: "free plan: max 3 agents", source: "docs/pricing.md:8", status: proposed}
conflicts:
  - {a: "README:12 text agents only", b: "ticket #41 any OpenRouter model", resolved_by: "PR #52 Q1"}
```
When code changes, statements on affected nodes are flagged, and the PR asks whether they still hold.

### 4.2 Code map (Q1, Q5)

**Base layer: graphify.**
- Builds the code graph by parsing source, deterministically, with no LLM.
- `--update` and `--watch` re-extract only changed files and report what's new.
- Its MCP queries let other parts ask about one region without loading the whole graph.
- Every edge is labeled EXTRACTED, INFERRED or AMBIGUOUS. **Only EXTRACTED edges can drive blocking tests.**
- In CI, run only extraction and JSON output (no clustering, no HTML report).
- graphify's LLM step is used only on docs, to propose intent.

**Our framework pass**, deterministic, one per stack. It starts with Next.js and FastAPI:

| Extracts | From |
|---|---|
| Pages and routes, components, props, state hooks, event handlers | Next.js / React source |
| `fetch` and other HTTP calls with URL patterns | frontend source |
| Endpoints with request and response models | FastAPI routes, Pydantic, OpenAPI |
| Tables, which endpoints read and write them | ORM models and migrations |
| **Input-flow edges:** form field → saved config → consumer | data-flow tracking across the above |
| **Frontend → API edges** | matching URL strings to route patterns |

**Node schema**
```json
{ "id": "ui:frontend/app/agents/ModelConfigForm.tsx#ModelConfigForm",
  "kind": "ui_component", "file": "...", "symbol": "ModelConfigForm",
  "attrs": {"area": "agents", "role": "user", "handles": []},
  "decision_points": ["provider", "model", "model_card", "api_key", "save"],
  "graphify_ref": "<node id in graphify-out/graph.json>" }
```
- **Stable IDs:** file plus symbol, with a rename tracker, so tests stay attached after refactors.
- **Runtime edges:** network calls seen during test runs add edges that static analysis can't see (for example URLs built at runtime).
- **Change impact:** changed files → changed nodes → walk the graph back to the flows that pass through them → only those tests re-run.

### 4.3 Test generation: the HAZOP method (Q3, Q4)

**The idea:** you can't list every possible user, but every user-caused bug has the same shape. The user makes a choice the system allows, and it breaks an assumption the system relies on without checking. So test cases come from **decision points × assumptions × guide words**.

**Step 1: decision points.** These come from the map, mechanically: what the user can enter, pick, when, in what order, how often, where.

**Step 2: assumptions.** Follow each value through input-flow edges to the components that use it. The LLM states what each consumer relies on, a human reviews the list, and code searches the path for guards. Each assumption ends up **guarded** (test the guard) or **unguarded** (high-priority test).

**Step 3: guide words** (a fixed list, adapted from HAZOP):

| Guide word | Applied to a user decision |
|---|---|
| NONE | empty, skipped, nothing chosen |
| MORE / LESS | too long, big, many, small |
| OTHER THAN | the wrong kind (image model for a text agent, PDF for an image, another provider's key) |
| PART OF | half-filled, truncated, incomplete |
| AS WELL AS | extra content: whitespace, extra fields, a second tab |
| AGAIN | repeat, double click, retry, save twice |
| EARLY / LATE | before something has loaded, after a session expired |
| BEFORE / AFTER / REVERSE | steps out of order, back, skipping ahead |
| CHANGE | changes mind midway, edits a value after it was used, or the outside world changes (model removed, key revoked) |

**Step 4: expected outcomes, defined once.**
- For any broken assumption the result must land at or above the rung that the intent policy requires (or the default, "blocked early or handled gracefully").
- It must **never**: crash, corrupt or duplicate data, fail with a cryptic error later, or fail silently.
- Invariants always hold: no data loss, and the UI matches the API, which matches the database.
- Exact outputs are needed only for happy paths, which developers already test.

**Step 5: rank and fill in with personas.**
- `priority = likelihood(persona would do it) × impact(money, data, security > functional > cosmetic) × unguarded bonus`.
- Personas also supply **realistic concrete values**: real wrong models, real typos, real wrong keys, all drawn from the real-world options for that domain.

```yaml
persona: beginner
knows: [what a chatbot is]
doesnt_know: [modalities, context length, tool calling, provider vs model]
habits:
  - copies names from blogs or screenshots
  - picks the first, newest or free option
  - fills required fields with anything
  - pastes config from somewhere else
motor: {double_click_prob: 0.08, misclick_sigma_px: 9}   # used by L3
```

**Step 6: the same method at three levels**

| Level | Decision points | The question each test asks |
|---|---|---|
| L1 one component | its own inputs and events | Does it handle the broken assumption itself? |
| L2 between components | what one component passes to the next | Does the sender check what the receiver relies on? Bad data goes **straight to the API**, skipping the UI. Messages are reordered, duplicated, delayed or dropped. |
| L3 end-to-end | the order of steps in a flow | Apply guide words to the steps: skip, reverse, repeat, abandon, return later, change an earlier choice after a later step |

**Test case schema**
```yaml
id: T-ModelConfigForm-OTHER_THAN-model-01
level: L1
node: ui:...#ModelConfigForm
decision_point: model
assumption: {text: "model accepts and returns text", consumer: "svc:agent_runtime.run", guarded: false}
guide_word: OTHER_THAN
value: {model: "<real image-only model>", source: persona:beginner}
expected: {min_outcome: block_on_save, source: "intent policy modality_mismatch (confirmed)"}
never: [crash, silent_failure, cryptic_error, corrupt_state]
priority: 0.92
```

### 4.4 Runners and detectors

| Level | Runner | Speed and cost |
|---|---|---|
| **L1 component lab** | Render the component in isolation: a generated entry point, auto-mocked context and APIs (MSW, using responses from the OpenAPI schema), served with Vite and HMR. Drive events with Playwright component testing. For backend functions, property-based testing (Hypothesis). | milliseconds to seconds, no LLM |
| **L2 interaction** | Static frontend↔API contract diff. API fuzzing from the schema (Schemathesis). Direct API calls with bad payloads. Message reorder, duplicate and delay. | seconds, no LLM |
| **L3 end-to-end** | Playwright with **persona agents**, the v0.1 design: screenshot-only perception, a noise layer (Fitts-law timing, misclicks, double clicks), small-model policy, shared state graph, habit memory. A sandbox with seeded data and stubbed payments, SMS and email. | minutes, small LLM on graph misses only |

**Detectors** (all deterministic):
- console and uncaught errors
- network 4xx and 5xx
- blank screens
- invariant checks against the database
- UI says success but the database disagrees (silent failure)
- role leaks
- axe-core accessibility checks
- which ladder rung the outcome reached
- friction metrics (L3)

**Replay verifier:**
- Each candidate finding is replayed with the same seed, then with 2 other seeds.
- **Confirmed**, **seed-specific** or **flaky**. Flaky findings are hidden by default.
- Duplicates are grouped by detector, node and error signature.

**Judge** (frontier LLM, L3 friction only): explains and ranks findings, and must cite step IDs. It never creates technical or state findings.

**Background scheduling:**
- runs only affected tests
- L1 and L2 on every save or agent edit, L3 on commit or PR
- runs when the machine is idle, within CPU and LLM budgets

### 4.5 Interfaces

#### 4.5.1 IDE extension (VS Code first)
When the developer selects code, the extension looks up its map node and shows one of three panels:

```
┌─ Map ───────────────┬─ Live render (isolated, HMR) ──────┬─ Intent & rules ────────────┐
│ ▾ AgentsPage        │ [idle] [saving] [error] [success]   │ purpose ✓ (session 11-27)   │
│   ▾ ModelConfigForm◄│  Provider [OpenRouter ▾]            │ modality_mismatch:          │
│   → PUT /api/agents │  Model    [<image model>    ▾]      │   block_on_save ✓ confirmed │
│   → agent_runtime   │  [ Save ]                           │ context_too_small: warn ?   │
├─ Fire guide words ──┴─────────────────────────────────────┴─────────────────────────────┤
│ [OTHER THAN: image model] [NONE: empty card] [AGAIN: save ×2] [CHANGE: model removed]   │
├─ Timeline ──────────────────────────────────────────────────────────────────────────────┤
│ Save → PUT /api/agents 200 ✗ (expected block) │ chat → agent_runtime 400 raw ✗ cryptic  │
├─ Tests 14 │ ✓ 9 │ ✗ 3 │ flaky 1 │ unconfirmed 1 ── Questions (2) ───────────────────────┤
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

| Selection | Panel |
|---|---|
| UI component | Live render in every state, guide-word buttons, cross-component timeline |
| Backend code | Behavior panel: sample inputs → outputs, calls, database effects, and the UI flows that use it (with a play button) |
| Anything | Intent and its sources, generated tests and results, open questions answerable in place |

If isolated rendering fails (heavy global state, server components), it falls back to **in-app mode**: the map gives the page that contains the component, and Playwright opens it, highlights the element and drives it.

#### 4.5.2 PR bot
- Posts at most 3 intent questions about the nodes the PR touched.
- Posts confirmed findings with replay commands.
- Flags intent statements that may be stale after the change.

#### 4.5.3 MCP server for the coding agent
- **Tools:** `get_intent(node)`, `get_findings(changed_files)`, `get_tests(node)`, `explain_finding(id)`.
- **The loop:** the developer asks for a feature, the agent edits, HumanSim generates and runs tests, and the agent reads the findings and fixes them in the same session.

---

## 5. Files in the repo

```
.humansim/
  intent/            # one YAML per component or flow (versioned, team-shared)
  rules/defaults/    # shipped universal rules (never crash, idempotent writes, a11y, auth...)
  rules/project/     # project-specific rules
  personas/          # persona profiles
  tests/generated/   # generated test cases (versioned, so reviewable in a diff)
  config.yaml        # budgets, levels, model slots
# Not committed (local only):
~/.humansim/<project>/  transcripts index, map cache, traces, screenshots, results
```

---

## 6. LLM usage

| Task | Model | When |
|---|---|---|
| Extract intent from conversations and docs | small | once at session end, new content only |
| State assumptions from how values are used | small or medium, human-reviewed | when nodes change |
| L3 per-step policy | small vision model | only on state-graph misses |
| Judge L3 friction | frontier | per friction cluster |
| Mapping, generation, scheduling, detection, replay, change impact | **none** | always |

---

## 7. Privacy and security
- Local by default. Transcripts never leave the machine unless the user opts in.
- Secrets (keys, tokens, `.env` contents) are redacted before any LLM call or storage.
- Teams share only `.humansim/` (intent, rules, generated tests) and findings.
- L3 runs only in a sandbox. Payments, SMS and email are stubbed, and production credentials are never used.
- Page content can try prompt injection on the L3 policy model, but it can only change that agent's next action. The control plane has no LLM, so injection can't affect scheduling, detection or reports.

---

## 8. Evaluation ("testing the tester")

| What | How | Target for v1 |
|---|---|---|
| Bug finding | Benchmark app with about 20 planted defects: messy-behavior bugs, valid-but-wrong inputs (e.g. modality mismatch), role leaks, silent failures, friction | Higher recall than (B0) a hand-written Playwright suite and (B1) Claude Code with Playwright MCP and persona prompts |
| False positives | Confirmed findings that aren't real | ≤ 1 per campaign |
| Intent extraction | Precision and recall of extracted statements against a hand-labeled set of 10 coding sessions | precision ≥ 0.8 |
| Assumption finding | Planted unguarded assumptions found | ≥ 80% |
| Question burden | Questions per PR, time to answer | ≤ 3 per PR, ≤ 30 seconds total |
| Speed | L1 and L2 time after a save | ≤ 30 seconds |
| Cost | LLM spend per developer-day | track it, and stay below B1 |

---

## 9. Milestones

| # | Deliverable | Shows |
|---|---|---|
| M0 | Benchmark app with planted defects, and baseline B1 | what "just use Claude" finds |
| M1 | **Code map**: graphify on TrustShield plus the Next.js and FastAPI pass, with input-flow and frontend→API edges | Q1 works on real code |
| M2 | **Intent capture**: Claude Code hook, extraction with sources, intent file, conflict detection | Q2 from real conversations |
| M3 | **HAZOP generator** for one form plus its API: decision points, assumptions, guide words, outcomes | Q3 and Q4 |
| M4 | **L1 and L2 runners** plus detectors and replay | first real findings |
| M5 | **IDE extension**: select code → map node → intent, live render, guide-word buttons, results | the demo |
| M6 | **MCP server** and PR bot with questions | closes the loop with the coding agent |
| M7 | **L3** persona agents with Playwright (the v0.1 design: noise, perception limits, state graph, habit memory) | full flows, friction |
| M8 | Chat adapter for RAG and agent targets | beyond web UIs |

**M1 to M5 make the first complete demo:** talk to Claude Code, then select the code it wrote and watch it get stress-tested live, with the intent you stated in the conversation.

---

## 10. Risks

| Risk | Mitigation |
|---|---|
| Noisy conversations produce wrong intent | Trust levels, latest decision only, code must still exist, confirmation before blocking |
| LLM misses or invents assumptions | Human review of the assumption list, required sources, planted-assumption benchmark |
| Auto-mocking components fails | Start with client React components, fall back to in-app mode |
| Too many questions | Risk ranking, at most 3 per PR, default rules answer universal cases |
| Intent goes stale | Flagged on affected nodes and asked about in the PR that changed them |
| Privacy of transcripts | Local first, redaction, opt-in sharing |
| Machine slowdown | Idle-time scheduling, budgets, change impact |
| One stack only | Framework passes are plugins. Next.js and FastAPI first. |
| Competition (Playwright agents, AI QA tools, AI labs) | The hard-to-copy parts are intent capture from conversations, the HAZOP generator, input-flow mapping, and the benchmark |

---

## 11. Open decisions
1. First target: TrustShield only, or also a small benchmark app built for planted defects?
2. Small-model choice: hosted API, or local open-weight model (depends on GPU)?
3. Research paper, product, or both? This changes the weight on M7 (realism study) versus M5 and M6 (developer experience).
4. Final name and repo location.

---

## Appendix A: Worked example (agent platform model picker)

1. **Conversation:** the developer tells Claude Code: "add a model picker so users can choose OpenRouter models for their text agents." The agent edits `ModelConfigForm.tsx` and `agents.py`. The watcher records the request (high trust) linked to both nodes.
2. **Map:** `ModelConfigForm` → `PUT /api/agents/{id}` → `agents` table → `agent_runtime.run`. An input-flow edge runs from the `model` field to `agent_runtime.run`.
3. **Assumptions** (from how `agent_runtime.run` uses the model): text in and out, tool support (it sends tools), enough context, the key matches the provider, the model exists. Only "not empty" is guarded.
4. **Conflict:** README says "text agents only", ticket #41 says "any model". It becomes question 1 on the next PR, and the developer answers "block on save". Question 2 is about tools, and the answer is "warn and disable".
5. **Generated tests** (ranked by the beginner persona):
   - L1: OTHER THAN an image model, OTHER THAN an embedding model, PART OF a model card, AS WELL AS trailing spaces
   - L2: another provider's key sent straight to the API, a bad config bypassing the form
   - L3: CHANGE to a model without tools after the agent was created, CHANGE where the model is removed by the provider, AGAIN with two tabs saving, BEFORE (chatting before the save finishes)
6. **Run:** L1 shows the form saves an image model (expected: block) ✗. L3 shows the first chat returns a raw 400 (cryptic) ✗. Both reproduce on replay.
7. **Interfaces:**
   - the IDE panel shows both failures on the live render
   - the MCP server gives them to Claude Code, which adds a modality check and a clear error
   - tests re-run and pass, and the PR shows the findings as resolved
