1|# atalariq/skills
2|
3|[![skills.sh](https://skills.sh/b/atalariq/skills)](https://skills.sh/atalariq/skills)
4|
5|A personal collection of agent skills for **OpenCode** and **Hermes Agents** — designed for Software Engineering, Backend Development, and DevOps/SRE workflows. Focus stack: **Go** and **TypeScript (Bun)**.
6|
7|Built on the [Agent Skills](https://agentskills.io/) open standard. Several skills adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
8|
9|## Quick Install
10|
11|```bash
12|npx skills add atalariq/skills
13|```
14|
15|Requires the [`skills` CLI](https://github.com/vercel-labs/skills) (from Vercel). Works with 55+ AI coding agents including OpenCode, Claude Code, Cursor, and Codex.
16|
17|## Core Workflow
18|
19|These skills form a pipeline from project setup through design, planning, and implementation:
20|
21|```
22|setup-workflow  →  setup-skills  →  grill-with-docs  →  to-prd  →  api-design-review  →  vertical-slice  →  to-issues  →  tdd
23|   (framework)      (init)          (domain model)     (spec)      (endpoint check)     (slice verify)    (breakdown)   (implement)
24|```
25|
26|1. **[`setup-workflow`](skills/setup-workflow/SKILL.md)** — Scaffold multi-agent collaboration framework: AGENTS.md, specs/, adrs/, PLAN.md, .hermes/context.md. Run first on any new repo.
27|2. **[`setup-skills`](skills/setup/SKILL.md)** — Initialize project structure: issue tracker, triage labels, domain doc layout. Run once per repo.
28|3. **[`grill-with-docs`](skills/grill-with-docs/SKILL.md)** — Stress-test your plan against the domain model, sharpen terminology, update `CONTEXT.md` inline as decisions crystallize.
29|4. **[`to-prd`](skills/to-prd/SKILL.md)** — Synthesize a PRD from the conversation context and publish it to your issue tracker.
30|4. **[`api-design-review`](skills/api-design-review/SKILL.md)** — Verify API design decisions before issues are created (naming, HTTP semantics, auth, pagination, error format).
31|5. **[`vertical-slice`](skills/vertical-slice/SKILL.md)** — Enforcement gate: ensure every issue is a true vertical slice before publishing.
32|6. **[`to-issues`](skills/to-issues/SKILL.md)** — Break the PRD into independently-grabbable issues using tracer-bullet vertical slices (HITL vs AFK).
33|7. **[`tdd`](skills/tdd/SKILL.md)** — Implement each issue with RED-GREEN-REFACTOR. Test behavior, not implementation. TS examples + Go appendix.
34|
35|

## Full Workflow Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ATALARIQ/SKILLS PIPELINE                             │
│                  Hermes (planning) → OpenCode (execution)                │
└──────────────────────────────────────────────────────────────────────────┘

  FRAMEWORK ──→ setup-workflow ───→ AGENTS.md, specs/, adrs/, PLAN.md
                              └──→ .hermes/, CLAUDE.md, .gitignore
                              └──→ Git init + worktree convention
  ─────────────────────────────────────────────────────────────────
                              │
  PLANNING  ──→ grill-with-docs ──→ Stress-test requirements
  (Hermes)                │
                          ├──→ to-prd ──→ PRD (spec artifact)
                          ├──→ api-design-review ──→ API contract
                          └──→ to-issues ──→ Vertical slice tasks
  ─────────────────────────────────────────────────────────────────
                              │
  EXECUTION ──→ Superpowers ──→ brainstorm → worktree → TDD → implement
  (OpenCode)        │              │          │        │       └──→ code
                    │              │          │        └──→ tests
                    │              │          └──→ isolation
                    │              └──→ spec-driven
                    │
                    ├──→ OMO-Slim ──→ Parallel agents (optional)
                    │       ├── Explorer ──→ codebase discovery
                    │       ├── Oracle ────→ research/docs
                    │       ├── Designer ──→ UI/architecture
                    │       └── Fixer ─────→ review + fix
                    │
                    └──→ execplan ──→ Long-running tasks with checkpoints
  ─────────────────────────────────────────────────────────────────
                              │
  REVIEW ────→ Subagent review (Superpowers / OMO-Slim Fixer)
                    │
                    ├──→ Pass → finish branch → rebase → PR
                    └──→ Fail → fix → re-review
  ─────────────────────────────────────────────────────────────────
                              │
  MERGE ────→ Human only (you)
                    │
                    ├──→ Final spec approval
                    ├──→ Deploy / release
                    └──→ Archive spec → update ADR → update PLAN.md


### Agent Mapping

```
Hermes (Riqa)                          OpenCode (+ plugins)
─────────────                          ─────────────────────
grill-with-docs                        Superpowers pipeline
to-prd                                 - brainstorm
api-design-review                      - worktree
to-issues                              - TDD
setup-workflow                         - subagents
handoff                                - review
code review (optional)                 - finish branch
task tracking (taz)                    OMO-Slim (optional)
                                        - Explorer / Oracle
                                        - Designer / Fixer
```


### Phase × Tool Matrix

| Phase | What happens | Tool/Agent | Artifact |
|-------|-------------|------------|----------|
| **0. Framework** | Init repo structure, shared context | Hermes + setup-workflow | AGENTS.md, specs/, adrs/ |
| **1. Planning** | Clarify requirements, write spec | Hermes + grill-to-prd chain | SPEC.md, PLAN.md |
| **2. Design** | API contracts, architecture review | Hermes + api-design-review | API docs, ADR |
| **3. Execution** | Code in isolation, TDD, commit | OpenCode + Superpowers | Working code + tests |
| **4. Review** | AI reviews AI, then human | OpenCode subagent + you | Review comments |
| **5. Merge** | Final approval, deploy | You only | Released artifact |
## All Skills
36|
37|### Setup
38|| Skill | Description |
39||-------|-------------|
40|| [`setup-workflow`](skills/setup-workflow/SKILL.md) | Scaffold multi-agent framework: AGENTS.md, specs, adrs, PLAN.md. Run first. |
41|| [`setup-skills`](skills/setup/SKILL.md) | Scaffold per-repo config: issue tracker, triage labels, domain docs. Run second. |
42|
43|### Planning
44|| Skill | Description |
45||-------|-------------|
46|| [`grill-me`](skills/grill-me/SKILL.md) | Grilling session — interview relentlessly about a plan or design. |
47|| [`grill-with-docs`](skills/grill-with-docs/SKILL.md) | Grilling + update CONTEXT.md and ADRs inline as decisions crystallize. |
48|| [`to-prd`](skills/to-prd/SKILL.md) | Synthesize PRD from conversation context → publish to issue tracker. |
49|| [`to-issues`](skills/to-issues/SKILL.md) | Break PRD into vertical slice issues (tracer bullets). |
50|
51|### Coding
52|| Skill | Description |
53||-------|-------------|
54|| [`tdd`](skills/tdd/SKILL.md) | RED-GREEN-REFACTOR loop. TS examples + Go appendix. |
55|| [`vertical-slice`](skills/vertical-slice/SKILL.md) | Pre-publish checklist: verify every issue is a true vertical slice. |
56|
57|### Architecture
58|| Skill | Description |
59||-------|-------------|
60|| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | Surface architectural friction, propose deepening opportunities — with HTML report. |
61|| [`api-design-review`](skills/api-design-review/SKILL.md) | Checklist-based API design review: naming, HTTP semantics, errors, auth, pagination. |
62|
63|### DevOps
64|| Skill | Description |
65||-------|-------------|
66|| [`setup-ci`](skills/setup-ci/SKILL.md) | `🚧 Deferred` — scaffold CI pipeline for Go or TypeScript/Bun. |
67|| [`dockerfile-review`](skills/dockerfile-review/SKILL.md) | `🚧 Deferred` — Dockerfile review checklist. |
68|| [`infra-grill`](skills/infra-grill/SKILL.md) | `🚧 Deferred` — infrastructure decision grilling. |
69|
70|### Git
71|| Skill | Description |
72||-------|-------------|
73|| [`git-guardrails`](skills/git-guardrails/SKILL.md) | Block destructive git commands — Opencode plugin (.ts) + Hermes shell hook (.sh). |
74|
75|### Productivity
76|| Skill | Description |
77||-------|-------------|
78|| [`handoff`](skills/handoff/SKILL.md) | Compact the current conversation into a handoff document for the next session. |
79|| [`manage-skills`](skills/manage-skills/SKILL.md) | Create new skills, review existing ones, or get grilled on skill design. |
80|
81|## Quick Walkthrough
82|
83|Here's a hands-on example of using these skills end-to-end for a new backend feature.
84|
85|### 1. Initialize the project
86|
87|```
88|/setup-skills
89|```
90|
91|The agent scans your repo (git remote, existing CLAUDE.md/AGENTS.md) and asks three questions:
92|
93|- **Issue tracker**: GitHub Issues (default) — we'll use `gh` CLI
94|- **Triage labels**: Stick with defaults (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix)
95|- **Domain docs**: Single-context layout (one CONTEXT.md at repo root)
96|
97|It creates `docs/agents/` with configuration files and adds a block to `AGENTS.md`. Now all other skills know where to read/write issues and domain vocabulary.
98|
99|### 2. Design the feature
100|
101|You have a rough idea: *"Users should be able to generate API keys for programmatic access."*
102|
103|```
104|/grill-with-docs
105|
106|I want users to be able to create and manage API keys for programmatic access to their data.
107|```
108|
109|The agent grills you:
110|- "Is an API key per-user or per-organization?"
111|- "Does 'manage' mean create/revoke/list, or also rotate?"
112|- "What scope does a key have? Read-only? Read-write? Admin?"
113|
114|As decisions are made, it updates `CONTEXT.md`:
115|```
116|API Key — a per-user credential for programmatic access. Has a scope (read, write, admin)
117|and a lifecycle (active, revoked). One user can have multiple active keys.
118|```
119|
120|### 3. Produce a PRD
121|
122|```
123|/to-prd
124|```
125|
126|The agent synthesizes everything from the conversation into a structured PRD:
127|
128|- **Problem Statement** — Users need programmatic access but sharing passwords is insecure
129|- **User Stories** — 8 stories covering key creation, listing, revocation, scoping, expiry
130|- **Implementation Decisions** — Module sketch, endpoint contracts, auth flow
131|- **Testing Decisions** — What to test (behavior) and what to mock (system boundaries)
132|
133|It publishes the PRD as a GitHub issue with the `ready-for-agent` label.
134|
135|### 4. Review API design
136|
137|Before creating implementation issues, the agent runs `api-design-review` automatically:
138|
139|```
140|⚠️ API design issues found:
141|1. Naming: PUT /api-key/:id conflicts with domain vocabulary — use /api-keys/:id
142|2. Pagination: GET /api-keys returns all keys — add cursor-based pagination
143|3. Auth: POST /api-keys requires user:write scope, not just user:read
144|```
145|
146|You fix these, then proceed.
147|
148|### 5. Break into issues
149|
150|```
151|/to-issues
152|```
153|
154|The agent drafts vertical slices and quizzes you:
155|
156|| # | Title | Type | Blocked by |
157||---|-------|------|------------|
158|| 1 | POST /api-keys — create with scope and expiry | AFK | None |
159|| 2 | GET /api-keys — list with cursor pagination | AFK | #1 |
160|| 3 | DELETE /api-keys/:id — revoke key | AFK | #1 |
161|| 4 | Auth middleware — API key validation | HITL | None |
162|
163|Before publishing, the agent silently runs `vertical-slice` to verify each issue is independently deployable. Issues that pass get published in dependency order.
164|
165|### 6. Implement with TDD
166|
167|```
168|/tdd
169|```
170|
171|For issue #1 ("POST /api-keys — create with scope and expiry"):
172|
173|```typescript
174|// RED: test fails
175|test("user can create API key with read scope", async () => {
176|  const key = await createApiKey(user.id, { scope: "read" });
177|  expect(key.scope).toBe("read");
178|  expect(key.createdAt).toBeInstanceOf(Date);
179|});
180|
181|// GREEN: minimal code to pass
182|async function createApiKey(userId, opts) {
183|  return db.apiKeys.create({ userId, scope: opts.scope, status: "active" });
184|}
185|
186|// REFACTOR: extract duplication, deepen modules
187|```
188|
189|Repeat for each issue — one RED→GREEN cycle at a time, vertical slice by vertical slice.
190|
191|---
192|
193|**Result**: You've gone from a vague idea to deployed, tested feature in 6 skills — each one enforcing quality at its specific gate.
194|
195|## Manual Installation
196|
197|If you prefer not to use the CLI:
198|
199|### OpenCode
200|
201|```bash
202|# Clone the repo
203|git clone https://github.com/atalariq/skills
204|
205|# Symlink skills to OpenCode skills directory
206|ln -s $(pwd)/skills/setup ~/.config/opencode/skills/setup
207|ln -s $(pwd)/skills/planning/grill-me ~/.config/opencode/skills/grill-me
208|# ... repeat for each skill
209|
210|# Or install as OpenCode plugins (for git-guardrails)
211|cp skills/git-guardrails/opencode-block-dangerous-git.ts .opencode/plugins/git-guardrails.ts
212|```
213|
214|### Hermes Agents
215|
216|```bash
217|git clone https://github.com/atalariq/skills
218|
219|# Symlink skills
220|ln -s $(pwd)/skills/setup ~/.hermes/skills/setup
221|ln -s $(pwd)/skills/planning/grill-me ~/.hermes/skills/grill-me
222|# ... repeat for each skill
223|
224|# Configure git-guardrails hook
225|chmod +x skills/git-guardrails/hermes-block-dangerous-git.sh
226|# Add to ~/.hermes/config.yaml hooks block
227|```
228|
229|## Credits
230|
231|Several skills adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT License):
232|
233|| Skill | Source |
234||-------|--------|
235|| `setup-skills` | adapted from `setup-matt-pocock-skills` |
236|| `grill-me` | direct copy (already generic) |
237|| `grill-with-docs` | adapted (added domain-term-only rule) |
238|| `to-prd` | adapted (`/setup-skills` + auto-run fallback) |
239|| `to-issues` | adapted (`/setup-skills` + auto-run fallback) |
240|| `tdd` | adapted (Go appendix added) |
241|| `improve-codebase-architecture` | adapted (cross-refs fixed, Explore generalized) |
242|| `handoff` | direct copy (already generic) |
243|| `manage-skills` | expanded from `write-a-skill` (added review + grill modes) |
244|
245|Original skills: `vertical-slice`, `api-design-review`, `git-guardrails`, `manage-skills`, DevOps placeholders.
246|
247|## License
248|
249|MIT — same as upstream [mattpocock/skills](https://github.com/mattpocock/skills).
250|