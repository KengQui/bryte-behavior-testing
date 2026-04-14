# Session Notes — General Agent Demo + Sync with rdy-core

Last updated: 2026-04-12 (Session 8 — tool call simulation + ID-02 spec fix)

---

## What was built this session

### 1. Completed `index-general-agent.html`

A new demo file (copied from `index.html`) that shows the architectural difference between two approaches to handling non-domain conversations:

- **Before panel** — current reality: orchestrator handles greetings, fallback, and out-of-scope messages directly via `type: TEXT`
- **After panel** — proposed architecture: orchestrator is a pure router only, a dedicated `RdyGeneralConversationAgent:1.0.0` handles all non-domain messages

**Changes from `index.html`:**

| What | Where | Why |
|------|-------|-----|
| Title, labels, footer | HTML | Frames it as architecture comparison, not spec rules demo |
| Suggestion chips | Both panels | Non-domain scenarios: greeting + capabilities, job loss, ambiguous intent, visa |
| `ORCHESTRATOR_AFTER` | JS | Pure-router version — routes everything via `type: AGENT`, never `type: TEXT` |
| `RdyGeneralConversationAgent` | Agent list, AGENT_NAME_MAP, AGENT_PROMPTS | New general agent |
| `sendToPanel()` | JS | Added `agentKey === 'general'` branch — skips mock data and spec includes |
| Diff bar prompts | JS | Rewritten to explain architectural difference, not spec rule differences |
| Diff bar labels | HTML + JS | "Before/After" and "orchestrator-direct / general agent" throughout |
| Pills regex | JS | Parses `(Reason: X)` instead of `(Rule: X)` |

**General agent prompt covers:**
- Identity (never reveal underlying tech)
- Greetings (warm, brief, 1–2 sentences)
- Capability questions (short summary, offer to help)
- Ambiguous intent (one clarifying question, never multiple)
- Out of scope (acknowledge + redirect, never dead-end)
- Sensitive topics — highest priority: job loss, crisis, distress → EAP reference
- Frustration / urgency (acknowledge emotion first)
- Fallback (say what you can't do, offer what you can)
- Compound intent (address all parts)
- Tone: plain language, short sentences, active voice, grounded not cheerful

---

### 2. Fixed orchestrator rules file mismatch

**Problem:** `index.html` was loading `OrchestratorRules.md` (XML-style, no priority order) but the actual production code uses `OrchestratorRules-plain.md` (plain English with an explicit rule priority order at the top).

This caused inconsistent behavior — the clarifying question for "Help me request leave for next month without messing up coverage" was sometimes skipped because the model followed the direct routing hint in the base prompt before reading the ambiguity rule.

**Root cause:** The base `ORCHESTRATOR_AFTER` prompt has direct routing hints (`"request leave" → RdyTimeOffRequestAgent`) that win over the ambiguity check in the appended rules file. `OrchestratorRules-plain.md` has a `### ROUTING (apply before sending to any agent)` priority block that makes the ambiguity check more explicit and reliable.

**Fix:** Updated both files to load `OrchestratorRules-plain.md`.

```
orchestratorRules: 'config/agents/includes/OrchestratorRules-plain.md'
```

---

### 3. Investigated RdyTimeOffRequestAgent versions

Found two versions in rdy-core:

| File | Version | Location | Feature toggle |
|------|---------|----------|----------------|
| `RdyTimeOffRequestAgent.json` | 3.0.124 | `registry/` (main folder) | `TIGER_TEAM_AGENTS_RDY_TIMEOFFREQUEST_AGENT` |
| `RdyTimeOffRequestAgentV4.yaml` | 0.0.11 | `registry/ta/pto/` | `TOR_AI_AGENT` |

V4 is the newer version (higher Jira ticket numbers: RS-107128 vs RS-78280). Both have `isProd: true`. Which is active depends on which feature toggle is on in the environment. Testing app still references v3.0.124.

**Key finding:** Neither agent handles "coverage" — they are PTO-only. The orchestrator **must** ask the clarifying question before routing, otherwise the coverage concern is silently dropped.

---

### 4. Synced agent versions with rdy-core

**Before → After:**

| Agent | Was | Now |
|-------|-----|-----|
| RdyAccrualsAgent | 1.0.1 | 1.2.0 |
| RdyMyPayInfo | 4.0.925 | 4.0.93 |
| RdyEmployeeSetupDirectDeposit | 1.0.17 | 1.0.58 |
| RdyTimesheetAgent | 3.0.132 | 3.0.134 |
| RdyLeaveAgent | 3.0.24 | 3.0.26 |
| RDYHolidayAgent | 2.2.13 | 2.2.15 |
| RdyCourseRecommendationAgent | 2.0.90 | 2.0.91 |
| RdyHrFormI9Helper | 0.0.29 | 1.0.9 |

Already in sync (no change needed): RdyTimeOffRequestAgent, RdyTimeOffCategoryAgent, RdyMyProfileAgent, RdyBenefitsAgent, RdyWFMTimeSheetChangeRequestAgent, RdyScheduleAgent, RdyPunchAgent.

---

## Files changed

- `index.html` — switched to `OrchestratorRules-plain.md`, updated 8 agent versions
- `index-general-agent.html` — completed (from previous session), switched to `OrchestratorRules-plain.md`, updated 8 agent versions

## Files NOT changed

- `config/agents/includes/OrchestratorRules-plain.md` — no changes, this is the authoritative file
- All other include files — no changes

---

## Open questions / next session

- Confirm with engineering which Time Off agent version is active (`TOR_AI_AGENT` toggle on or off?)
- The base prompt routing hint `"request leave" → RdyTimeOffRequestAgent` still competes with the ID-05 ambiguity rule — may need a more structural fix if `OrchestratorRules-plain.md` doesn't make it reliable enough
- ADK migration discussion (parked from previous session) — how to articulate to leadership why behavior design shouldn't be an afterthought

---

## Session 2 — Coverage clarification debugging (2026-04-12)

### Problem
After the previous session's fixes, "Help me request leave for next month without messing up coverage" was still routing directly to an agent instead of asking a clarifying question (ID-05).

### Investigation

**Confirmed via `AgentConfigTransformer.java` and `Constants.java` in rdy-core:**
- `"orchestratorRules": true` in `RdyDemoUXSupervisor.json` injects `config/agents/includes/OrchestratorRules.md`
- That file uses **XML format** (`<rule id="ID-05">`, `<priority-order>`, etc.)
- `OrchestratorRules-plain.md` does NOT exist in rdy-core — it only exists locally in the test app
- The previous session notes were wrong: the dev environment uses the XML version, not the plain version

**`RdyDemoUXSupervisorUS2DEV` is not a separate file.** It's `RdyDemoUXSupervisor.json` deployed to the US2DEV environment. The platform appends the environment name at runtime. No separate config exists in rdy-core.

**Root cause of the bug — three compounding issues:**

| Issue | What was happening |
|-------|-------------------|
| Routing hints in base prompt | `"request leave" → RdyTimeOffRequestAgent` fired before ID-05 could check for ambiguity |
| Wrong rules file | Test app was loading `OrchestratorRules-plain.md` (plain English); dev uses `OrchestratorRules.md` (XML) |
| Binary routing framing | "If you know → TEXT / if you don't → AGENT" told the model to always delegate when it recognized a service — never pausing to clarify |

### Fixes applied to `index.html`

**1. Removed ROUTING INTENT block from `ORCHESTRATOR_AFTER`**

The block added in March 2026 (`"request leave" → RdyTimeOffRequestAgent`) was overriding ID-05. Removed entirely. The dev environment has no routing hints.

**2. Switched from `OrchestratorRules-plain.md` to `OrchestratorRules.md`**

```js
// Before
orchestratorRules: 'config/agents/includes/OrchestratorRules-plain.md'

// After
orchestratorRules: 'config/agents/includes/OrchestratorRules.md'
```

The local `OrchestratorRules.md` was confirmed in sync with rdy-core (same content).

**3. Fixed routing framing in `ORCHESTRATOR_AFTER` base prompt**

```
// Before (two lines)
If you know the answer, respond with type TEXT.
If you do NOT know the answer and need to delegate → type AGENT.

// After (one line)
Use type TEXT when you can answer directly, need to ask a clarifying question, or handle the request yourself. Use type AGENT with the exact '<name>:<version>' format to delegate to a listed service.
```

The old framing gave the model only two options and never mentioned clarifying questions. The new framing matches the dev environment's `RdyDemoUXSupervisor.json` wording.

### Status at end of session
Fixes applied, testing still in progress. Clarification behavior not yet confirmed working.

### Key structural difference still open
`ORCHESTRATOR_AFTER` is still a flat unstructured prompt, while `RdyDemoUXSupervisor.json` uses a clean array of 10 named instructions (`RESPONSE CONTRACT`, `ROUTING LOGIC`, `IDENTITY`, `SECURITY`, etc.). The test app duplicates some things that in the dev environment come entirely from `OrchestratorRules.md`. This structural mismatch may still cause conflicts.

### Files changed this session
- `index.html` — removed ROUTING INTENT block, switched to `OrchestratorRules.md`, fixed routing framing in `ORCHESTRATOR_AFTER`

### Files NOT changed
- `config/agents/includes/OrchestratorRules.md` — already in sync with rdy-core, no changes needed
- `config/agents/includes/OrchestratorRules-plain.md` — still exists locally but no longer loaded
- `index-general-agent.html` — not updated this session (still loads `OrchestratorRules-plain.md`)

### Open questions / next session
- Confirm whether coverage clarification is now working after today's fixes
- Consider restructuring `ORCHESTRATOR_AFTER` to match `RdyDemoUXSupervisor.json`'s named instruction format — may resolve remaining conflicts
- Update `index-general-agent.html` to match same fixes applied to `index.html`
- ADK migration discussion (still parked)

---

## Session 3 — Sync test app to US2DEV (2026-04-12)

### What was found

Located the actual `RdyDemoUXSupervisorUS2DEV` file (v0.0.21). This corrects two errors from Session 2:

- **Session 2 was wrong**: it said "RdyDemoUXSupervisorUS2DEV is not a separate file." It IS a real, distinct config.
- **Session 2 was wrong**: it said the dev environment uses `OrchestratorRules-plain.md`. The US2DEV file confirms it uses `OrchestratorRules.md` (XML format) — which Session 2 already fixed.

### Key findings from the US2DEV file

| Finding | Detail |
|---------|--------|
| Model | `gemini-2.5-flash` — test app was already using this, no change needed |
| Prompt structure | Flat `instructions` array: OrchestratorRules XML injected first, then named blocks (RESPONSE CONTRACT, ROUTING LOGIC, etc.) appended after |
| OrchestratorRules content | Confirmed in sync with local `OrchestratorRules.md` |
| Time Off agent | V4 is active (`RdyTimeOffRequestAgentV4:0.0.10`) — confirms `TOR_AI_AGENT` toggle is ON |
| TimeOffCategoryAgent | Not present in US2DEV — retired or merged into V4 |

### Agent versions in US2DEV (full list for employee-facing agents)

| Agent | US2DEV version |
|-------|----------------|
| RdyAccrualsAgent | 0.0.146 |
| RdyTimeOffRequestAgentV4 | 0.0.10 |
| RdyMyPayInfo | 7898.0.1030 |
| RdyEmployeeSetupDirectDeposit | 0.0.11 |
| RdyScheduleAgent | 1.0.49 |
| RdyTimesheetAgent | 3.0.171 |
| RdyWFMTimeSheetChangeRequestAgent | 0.0.16 |
| RdyPunchAgent | 1.2.139 |
| RdyMyProfileAgent | 2.4.46 |
| RdyBenefitsAgent | 0.0.97 |
| RdyLeaveAgent | 3.1.31 |
| RdyHolidayAgent | 2.2.43 |
| RdyCourseRecommendationAgent | 2.0.95 |
| RdyHrFormI9Helper | 0.0.10 |

### Changes made to `index.html`

Five things updated to match US2DEV:

1. **Agent versions** — both ORCHESTRATOR_BEFORE and ORCHESTRATOR_AFTER agent lists updated to US2DEV versions
2. **Agent name** — `RdyTimeOffRequestAgent:3.0.124` (V3) replaced with `RdyTimeOffRequestAgentV4:0.0.10` in both panels
3. **Agent removed** — `RdyTimeOffCategoryAgent:1.0.47` removed from both panels (not in US2DEV)
4. **Agent descriptions** — updated to match US2DEV wording; V4 description is most critical: "only if it is explicitly PTO-related" and "MUST NOT be used for Leave of Absence related queries"
5. **`AGENT_NAME_MAP`** — updated key from `RdyTimeOffRequestAgent` to `RdyTimeOffRequestAgentV4`; removed `RdyTimeOffCategoryAgent` and duplicate `RDYHolidayAgent` entries

**Not changed:** ORCHESTRATOR_BEFORE routing framing ("If you know the answer → TEXT / If you don't → AGENT") — this is intentional. The BEFORE panel tests the orchestrator without behavior spec; that framing represents real current behavior.

### Coverage clarification — still unresolved

After all updates, the coverage clarification bug may still exist. Testing was interrupted before confirming which panel the user was on (Before vs After). If it's the After panel, ID-05 is still not firing.

The V4 description change is the main new factor — it should discourage routing when intent is ambiguous. But this is unconfirmed.

### Open questions / next session
- Confirm which panel the user was testing (Before or After) — determines if bug is real or expected
- If After panel: ID-05 still not firing — investigate whether OrchestratorRules.md is loading correctly, or whether prompt order needs to change
- Update `index-general-agent.html` to match same changes applied to `index.html`
- ADK migration discussion (still parked)

---

## Session 4 — Root cause found + ORCHESTRATOR_AFTER rewritten to match dev env (2026-04-12)

### Root cause of all previous sessions

**The test app was never being served from a local server.**

The app was being opened by double-clicking `index.html` (file:// protocol). When loaded this way:
- `fetch()` calls for local files fail silently
- `includes.orchestratorRules` was always empty
- OrchestratorRules.md — including ID-05 — was **never part of the After panel's prompt**
- All the prompt debugging in Sessions 2 and 3 was fixing a problem that didn't exist in the prompt

### Fix

Start a local server before testing:

```
cd ~/Projects/bryte-behavior-testing
python3 -m http.server 8080
```

Then open `http://localhost:8080` in the browser. Leave the Terminal window open while testing.

Once the server was running, ID-05 fired correctly on the first try — no prompt changes needed.

### ORCHESTRATOR_AFTER rewritten to match dev env

With the server running and the real issue resolved, the next task was to make the After panel properly mirror `orchestratrodev.txt` (RdyDemoUXSupervisorUS2DEV v0.0.21).

**Problem with the old ORCHESTRATOR_AFTER:**
- Missing named blocks that exist in the dev env: IDENTITY, OUT-OF-SCOPE TOPICS, SECURITY (3 blocks), DECLINING REQUESTS
- RESPONSE CONTRACT wording didn't match dev env ("or need to ask a clarifying question" was added in Session 2 — dev env doesn't say this; ID-05 in OrchestratorRules owns clarifying question behavior)
- PERMISSION CHECKING block was removed during debugging (unnecessary)
- No consistent structure

**New ORCHESTRATOR_AFTER — named blocks matching dev env order and wording exactly:**

| Block | Status |
|-------|--------|
| RESPONSE CONTRACT | Wording fixed to match dev env |
| ROUTING LOGIC | Was already correct |
| IDENTITY | Added — was missing |
| OUT-OF-SCOPE TOPICS | Added — was missing |
| SECURITY — USER-VISIBLE TEXT | Added — was missing |
| SECURITY — TERMINOLOGY AND BYPASS | Added — was missing |
| SECURITY — RESPONSE VALIDATION | Added — was missing |
| [DEMO CONTEXT] | Added here only — browser limitation, right before PERMISSION CHECKING |
| PERMISSION CHECKING | Restored — exact dev env wording |
| PERMISSION CACHING AND FALLBACK | Adapted — removed navigation tools (not in test app) |
| DECLINING REQUESTS | Added — was missing |
| Available agents | Kept — hardcoded in test app; in dev env injected by platform |

**DEMO CONTEXT (the only test-app-only addition):**
> CheckPermissionsREST cannot run in a browser. Apply all OrchestratorRules — including ID-05 ambiguity checks and clarifying questions — before determining routing intent. Once routing intent is confirmed, treat all listed agents as accessible (hasAccess=true) and respond with type AGENT without calling the tool.

Placed right before PERMISSION CHECKING so the model reads the routing rules first, then understands the browser limitation for the tool call.

**Prompt order (restored to match dev env):**
```js
function getAfterOrchestratorPrompt() {
  return includes.orchestratorRules + '\n\n' + ORCHESTRATOR_AFTER;
}
```

### Files changed this session
- `index.html` — ORCHESTRATOR_AFTER fully rewritten; prompt order fixed

### Files NOT changed
- `config/agents/includes/OrchestratorRules.md` — no changes
- `index-general-agent.html` — still not updated (carried over from previous sessions)

### Open questions / next session
- Update `index-general-agent.html` to match all changes applied to `index.html` (Sessions 2, 3, and 4)
- ADK migration discussion (still parked)

---

## Session 5 — Mock data updated to Apr–Jun 2026 (2026-04-12)

### Schedule mock data

Updated from "week of Mar 17–21, 2026" to cover the full period **Apr 1 – Jun 15, 2026**.

10 weeks of data now included:

| Week | Days worked | Notes |
|------|------------|-------|
| Apr 7–11 | Mon–Thu, Fri off | Split shift Wed |
| Apr 14–18 | Mon–Thu, Fri off | Split shift Wed |
| Apr 21–25 | Mon off Tue, Wed–Fri | Split shift Thu |
| Apr 28 – May 2 | Mon–Tue, Wed off, Thu–Fri | Split shift Fri |
| May 5–9 | Mon–Thu, Fri off | Split shift Tue |
| May 12–16 | Mon, Tue off, Wed–Fri | Split shift Thu |
| May 19–23 | Mon–Thu, Fri off | Split shift Wed |
| May 25–29 | Mon = Memorial Day holiday, Tue–Fri | Split shift Thu |
| Jun 2–6 | Mon–Tue, Wed off, Thu–Fri | Split shift Thu |
| Jun 9–13 | Mon–Wed, Thu off, Fri | Split shift Wed |
| Jun 14–15 | Mon–Tue only (end of period) | Partial week |

**Known issue flagged (not yet fixed):** The schedule data uses "Mon Apr 7" etc. but Apr 7, 2026 is actually a **Tuesday** — the first Monday of April 2026 is Apr 6. The week labels and day-of-week abbreviations are off by one. Needs to be corrected (weeks should start Apr 6, Apr 13, Apr 20, etc.).

### Timesheet mock data

Updated from "Pay Period: Mar 2–15, 2026" to the current pay period **Apr 1–15, 2026**.

- Worked days Apr 1–10 (8 days), with Apr 3 showing 7.50 hrs (0.50 hrs short) as a realistic discrepancy
- Apr 13–15 marked as not yet logged (future days in current period)
- Total worked: 63.50 of 64.00 hrs scheduled to date

### Files changed this session
- `index.html` — schedule mock data and timesheet mock data updated

### Open questions / next session
- ~~Fix schedule day-of-week labels~~ — fixed in Session 6
- Update `index-general-agent.html` to match all changes applied to `index.html`
- ADK migration discussion (still parked)

---

## Session 6 — Schedule labels fixed + ID-05 / ID-02 examples updated (2026-04-12)

### 1. Fixed schedule day-of-week labels in `index.html`

April 1, 2026 = Wednesday, so the first Monday of April is Apr 6 (not Apr 7). All weeks were off by one day.

**All 10 weeks shifted back by 1 day:**

| Old (wrong) | New (correct) |
|-------------|---------------|
| Week of Apr 7–11 | Week of Apr 6–10 |
| Week of Apr 14–18 | Week of Apr 13–17 |
| Week of Apr 21–25 | Week of Apr 20–24 |
| Week of Apr 28 – May 2 | Week of Apr 27 – May 1 |
| Week of May 5–9 | Week of May 4–8 |
| Week of May 12–16 | Week of May 11–15 |
| Week of May 19–23 | Week of May 18–22 |
| Week of May 26–30 | Week of May 25–29 |
| Week of Jun 2–6 | Week of Jun 1–5 |
| Week of Jun 9–13 | Week of Jun 8–12 |
| Week of Jun 14–15 (Mon+Tue, 16 hrs) | Week of Jun 15 (Mon only, 8 hrs) |

Jun 14 was removed entirely — it is a Sunday. Jun 15 (Monday) is now the only day in the final partial week. Memorial Day (Mon May 25) was already correctly labeled.

---

### 2. Investigated "Help me request leave without messing up coverage" scenario

Tested the clarifying question behavior and identified two spec issues in `OrchestratorRules.md`.

**Finding 1 — Wrong perspective in clarifying question**

Both ID-05 and ID-02 used "your team's shifts are covered" — framing the concern from the team's perspective. The employee is worried about their own shifts, not the team's schedule in general. Fixed to "your shifts are covered while you're out."

**Finding 2 — ID-02 example promised something Bryte can't do**

The old example after "team shifts" said: "Would you like to check your team's shift coverage first?" — but `RdyScheduleAgent` has no tools for team-level data. Verified in rdy-core:

- `security_id`: `VIEW_PERSONAL_SCHEDULE`
- Tools: `GetEmployeeSchedule`, `GetOpenShiftsForEmployee`, `GetEmployeeHolidays`, `CalculateShiftWorkingHours`
- All tools are employee-scoped — no team coverage capability exists

**Resolution:** Simplified the ID-02 example to use "my shift" (user checks their own schedule before requesting leave). Both steps are fully deliverable by Bryte.

---

### 3. Found why ID-02 doesn't fire after clarification

After updating the examples, the LLM still gave navigation instructions instead of routing. Root cause: **ID-02's trigger never matched.**

ID-02's trigger requires:
> "User's message contains more than one clear, unambiguous intent. Signals: multiple tasks connected by 'and,' 'also,' 'then,' 'after that.'"

When the user replies "my shift" — that's a single word. No compound intent signals. ID-02's trigger doesn't fire, so the action instruction "re-evaluate the original message for compound intent" is never reached.

**Fix:** Added one line to ID-05's action — the rule that IS firing:
> "After the user answers the clarifying question, re-evaluate the original message for compound intent (ID-02) before routing."

This ensures the re-evaluation happens through ID-05, not through ID-02's trigger.

---

### 4. LLM still gave navigation instructions after spec fix

Even with the ID-05 fix, the model continued responding with TEXT and step-by-step navigation instructions ("Go to the Time Off section...") instead of routing to an agent.

**Root cause: RESPONSE CONTRACT and ROUTING LOGIC are too permissive.**

Both the test app and dev env (`orchestratrodev.txt`) have identical wording:

- **RESPONSE CONTRACT:** "Use TEXT when you can answer directly."
- **ROUTING LOGIC:** "If no listed agent can handle the request, respond yourself using type TEXT."

The model interprets "can answer directly" as permission to give navigation instructions. Nothing explicitly forbids it.

**Dev env difference:** In the dev env, when the model falls back it uses real navigation tools (`GetNavigationPath` + `CreateNavigationURL`) which produce a **clickable button** — not manual text steps. That's better UX but still wrong behavior for this scenario.

**Fix location: supervisor JSON (engineering-owned)**

This is not a spec change — it's a change to the RESPONSE CONTRACT and ROUTING LOGIC blocks in `RdyDemoUXSupervisorUS2DEV.json`. The fix is to constrain TEXT responses:

> Only use TEXT for clarifying questions, acknowledgments, and genuinely out-of-scope requests. If the task involves live data or an action that a listed agent handles, always use AGENT — never give navigation instructions.

---

### Files changed this session
- `index.html` — schedule day-of-week labels corrected
- `config/agents/includes/OrchestratorRules.md` — three changes:
  - ID-05 example: "team's shifts" → "your shifts while you're out"
  - ID-02 example: "team shifts" → "my shift"; assistant response now shows schedule-first flow
  - ID-05 action: added line to re-evaluate original message for compound intent after clarification

### Files NOT changed
- `index-general-agent.html` — still not updated (carried over)

### Open questions / next session
- Update `index-general-agent.html` to match all changes applied to `index.html`
- Engineering fix needed: RESPONSE CONTRACT and ROUTING LOGIC in supervisor JSON — constrain TEXT to clarifying questions / acknowledgments / out-of-scope only; always use AGENT when a listed agent can handle the task
- Test whether updated ID-05 / ID-02 examples + new ID-05 action line change LLM behavior
- ADK migration discussion (still parked)

---

## Session 7 — Root cause of routing failure found + DEMO CONTEXT fix (2026-04-12)

### Root cause

**Confirmed:** Before panel (no OrchestratorRules.md) routes to the correct agent. After panel (with OrchestratorRules.md) does not. This isolated the problem to the spec file injection.

**Root cause — two things in OrchestratorRules.md were teaching the orchestrator to send TEXT instead of AGENT:**

1. **FMT-11** — "Open with 1–2 sentences stating what you're about to do — every response, regardless of topic or task type." The orchestrator followed this and produced a preamble in its routing response (e.g., "I can help with both your schedule and holidays. Let's start with your schedule."), returning type TEXT instead of type AGENT.

2. **ID-02 example** — The assistant response in the example literally shows: "Got it. I'll pull up your schedule for next month so you can see what you're working, then we can submit the leave request. Let's start with your schedule." The model was copying this example as a TEXT response.

**Why this doesn't happen in the dev env:** The orchestrator outputs pure routing JSON (`{"type": "AGENT", "response": "RdyScheduleAgent:1.0.49", ...}`). JSON has no room for FMT-11 to fire. FMT-11 and the ID-02 transition text apply to the *agent's* response, not the orchestrator's routing decision. The spec is correct — the test app needed clearer context about which layer these rules belong to.

**The spec does not need fixing.** FMT-04 ("always leave a next step") and FB-01 ("never dead-end") are also not violated — the TEXT preamble responses did include next steps. The dead end was an architectural artifact of the test app context, not a spec failure.

---

### Key discovery: test app already has two-call architecture

Mid-session it was incorrectly stated that "the LLM plays both orchestrator and agent in one turn." This was wrong. The test app already has the correct two-call architecture (added in a prior session):

- **Call 1 (orchestrator):** JSON mode → routing decision only
- **Call 2 (agent):** Natural language → actual user-facing response using agent prompt + mock data

No rewrite was needed. The architecture was already correct.

---

### Fix attempts — what didn't work and why

Several fixes were tried before the correct one was found. All involved adding or changing ORCHESTRATOR_AFTER wording in the test app:

| Attempt | What was changed | Why it didn't work |
|---------|-----------------|-------------------|
| 1 | RESPONSE CONTRACT — "Use TEXT only for clarifying questions and genuinely out-of-scope requests" | Model still gave navigation instructions — "explaining how to request leave" is still TEXT by this definition |
| 2 | ROUTING LOGIC — "never give navigation instructions, route even from general knowledge" | Model interpreted "step-by-step guidance" differently than intended |
| 3 | DEMO CONTEXT — "FMT-11 and ID-02 examples apply to agent, not orchestrator; route immediately" | Still fired TEXT — DEMO CONTEXT was too far into the prompt to override FMT rules read earlier |
| 4 | Added "ORCHESTRATOR ROUTING CONTEXT" override at top of ORCHESTRATOR_AFTER | Diverged from dev env; wrong approach |

---

### Correct root cause (revised from earlier in this session)

Reading `orchestratrodev.txt` directly revealed the real enforcement mechanism in the dev env:

**PERMISSION CHECKING block:** "Before first delegation to any agent, call CheckPermissionsREST. On hasAccess=true, respond immediately with type AGENT — **no intermediate TEXT**."

This is what prevents preambles in the dev env — not the RESPONSE CONTRACT wording. When CheckPermissionsREST returns hasAccess=true, PERMISSION CHECKING overrides everything and forces immediate AGENT. FMT-11 never gets a chance to influence the response.

In the test app, CheckPermissionsREST cannot run in a browser, so this chain never fires — leaving the model to fall back on FMT-11 and produce TEXT responses.

**The RESPONSE CONTRACT and ROUTING LOGIC in the dev env are correct as-is.** Earlier changes to tighten them were wrong and were reverted.

---

### Final fix applied

**1. Reverted** RESPONSE CONTRACT and ROUTING LOGIC to exactly match dev env wording.

**2. Reverted** "ORCHESTRATOR ROUTING CONTEXT" block — removed entirely, not in dev env.

**3. Updated DEMO CONTEXT** to accurately simulate the CheckPermissionsREST → hasAccess=true → PERMISSION CHECKING chain:

> "For any listed agent that covers the user's request, treat CheckPermissionsREST as having returned hasAccess=true. Apply PERMISSION CHECKING exactly as written: respond immediately with type AGENT — no intermediate TEXT."

This is minimal and faithful — it supplies the missing tool result, then lets the existing PERMISSION CHECKING rule do its job, exactly as in the real system.

---

### Engineering recommendation (supersedes Session 6)

**Session 6's recommendation to change RESPONSE CONTRACT and ROUTING LOGIC in the supervisor JSON is withdrawn.** Those blocks are correct in the dev env. The real routing enforcement comes from PERMISSION CHECKING, which already works correctly. No engineering change needed for routing behavior.

---

### Files changed this session
- `index.html` — multiple iterations on DEMO CONTEXT, RESPONSE CONTRACT, ROUTING LOGIC; final state: RESPONSE CONTRACT and ROUTING LOGIC match dev env exactly; DEMO CONTEXT simulates hasAccess=true → PERMISSION CHECKING rule

### Files NOT changed
- `config/agents/includes/OrchestratorRules.md` — spec is correct, no changes needed
- `index-general-agent.html` — still not updated (carried over)

### Open questions / next session
- Confirm final DEMO CONTEXT fix resolves routing — not yet tested at end of session
- Update `index-general-agent.html` to match all changes applied to `index.html`
- ADK migration discussion (still parked)

---

## Session 8 — Tool call simulation + ID-02 spec fix (2026-04-12)

### Bug tested

"Help me request leave for next month without messing up coverage" → clarifying question about "coverage" (ID-05) → user types "my shift" → orchestrator outputs TEXT preamble instead of routing to Schedule Agent.

### Key finding: ID-02 examples override PERMISSION CHECKING

**DEMO CONTEXT doesn't work.** The model reads the instruction to "treat hasAccess=true" but still copies the ID-02 example's TEXT preamble. An instruction alone isn't strong enough to override a concrete example.

**Tool call simulation works.** Built a fake `CheckPermissionsREST` using Gemini's function calling API. The model actually calls the tool, gets `hasAccess: true`, and then PERMISSION CHECKING fires correctly — the model outputs `type: "AGENT"`.

BUT: even with the tool call returning hasAccess=true, the model still copied the old ID-02 example text as a TEXT response. The ID-02 examples were literally teaching the model to output TEXT preambles.

**Root cause confirmed: the ID-02 examples in OrchestratorRules.md are a spec bug affecting both the test app AND the real system.** The model follows examples over instructions, even after real tool calls.

### Spec fix — OrchestratorRules.md (REAL SYSTEM FIX)

Changed both ID-02 examples from TEXT preambles to bracket routing notation:

**Example 1 (line 266):**
```
<!-- Before -->
<assistant>I'll help with all three — one at a time. Starting with your address since your withholding and benefits depend on your state. Once that's done, we'll move to withholding, then benefits.</assistant>

<!-- After -->
<assistant>[Routes to Profile Agent — three intents detected: (1) update address, (2) review tax withholding, (3) check benefits. Address first because withholding and benefits depend on the user's state.]</assistant>
```

**Example 2 (line 272):**
```
<!-- Before -->
<assistant>Got it. I'll pull up your schedule for next month so you can see what you're working, then we can submit the leave request. Let's start with your schedule.</assistant>

<!-- After -->
<assistant>[Routes to Schedule Agent — two intents detected: (1) check shift coverage, (2) submit leave. Schedule first because it's a dependency for the leave decision.]</assistant>
```

After this fix, the model outputs `type: "AGENT"` instead of `type: "TEXT"`. This is the one change that needs to go to the real system.

### Test app plumbing — index.html (TEST APP ONLY)

Four test-app-only changes to work around Gemini API limitations:

| Change | Why needed |
|--------|-----------|
| **Tool call simulation** (`PERMISSION_TOOL` constant + tool call loop in `callGemini`) | DEMO CONTEXT isn't strong enough; the model needs an actual tool call to trigger PERMISSION CHECKING behavior |
| **`responseMimeType` disabled when tools active** | Gemini API returns 400 when `responseMimeType: 'application/json'` is combined with function calling. Added `!tools` guard. |
| **`checkedAgents` fallback** | Without `responseMimeType`, the model says `type: "AGENT"` but puts descriptive text in the `response` field instead of the agent name. The fallback uses the first agent that was permission-checked. |
| **JSON parse fallback** | Without `responseMimeType`, the model can return plain text (e.g., the ID-05 clarifying question) not wrapped in JSON. Added graceful fallback to treat plain text as `type: "TEXT"`. |
| **Compound intent note** | When multiple agents are permission-checked, tells the agent to just handle its part and not disclaim other agents' capabilities (e.g., "go to HR for leave"). |
| **Cache-busting on `fetch()`** | Browser cached old .md files even on hard refresh. Added `?v=${Date.now()}` to all include file fetches. |

### What's working at end of session

| Step | Status |
|------|--------|
| ID-05 fires — clarifying question about "coverage" | ✅ Working |
| Tool calls — CheckPermissionsREST for Schedule + TimeOff agents | ✅ Working |
| Routing — `type: "AGENT"` to Schedule Agent | ✅ Working (via checkedAgents fallback) |
| Schedule data displayed | ✅ Working — full May 2026 schedule table shown |
| Agent disclaimer suppressed | ⚠️ Partially — compound note helps but agent still occasionally says "I can't process leave requests" |

### What needs to go to the real system

| Change | File | Action |
|--------|------|--------|
| ID-02 examples → bracket routing notation | OrchestratorRules.md | **Flag to engineers — this is a spec bug** |
| Everything else | index.html | No action — test app plumbing only |

### What might need investigation in the real system

The Schedule Agent disclaiming leave capabilities ("I can't process leave requests, go to HR") was observed in the test app when the agent sees the full conversation history about a compound intent. **Unknown** whether the real system has the same issue — depends on how the real orchestrator manages conversation context when routing to agents. Worth testing in US2DEV.

If confirmed, the fix would be a new rule in **AgentBehavior.md**:
> When conversation context includes tasks outside your scope, focus on your task only. Do not direct users to HR or their manager for tasks the system supports. Other services will handle the remaining tasks.

### Files changed this session
- `config/agents/includes/OrchestratorRules.md` — ID-02 examples changed to bracket routing notation (real system fix)
- `index.html` — tool call simulation, checkedAgents fallback, JSON parse fallback, compound intent note, cache-busting (all test app only)

### Files NOT changed
- `config/agents/includes/AgentBehavior.md` — no changes (compound intent note is test-app-only for now)
- `index-general-agent.html` — still not updated (carried over)

### Open questions / next session
- Test the agent disclaimer behavior in the real US2DEV system — does the Schedule Agent also disclaim leave capabilities there?
- If yes, add compound intent rule to AgentBehavior.md
- Update `index-general-agent.html` to match all changes applied to `index.html`
- ADK migration discussion (still parked)
