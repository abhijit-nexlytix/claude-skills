# claude-skills

A collection of Claude Code skills for use with the Claude Code CLI. Each skill lives in its own directory as a `SKILL.md` file.

## Installation

Copy any skill's `SKILL.md` into your project's `.claude/skills/` directory (or your global `~/.claude/skills/` directory for use across all projects):

```text
.claude/
  skills/
    deep-plan/SKILL.md
    terse-mode/SKILL.md
    verify-handoff/SKILL.md
```

Once installed, the skills are available as slash commands in Claude Code.

---

## Skills

### 1. Deep Plan (`/deep-plan`)

**File:** [deep-plan/SKILL.md](deep-plan/SKILL.md)

Delegates the planning step of a complex task to an Opus sub-agent while the main (cheaper) model handles execution. Useful when your conversation is running on Sonnet or Haiku but the task needs Opus-quality reasoning to plan well.

**Triggers:**

- `/deep-plan`
- Natural language: `plan this carefully`, `think hard first`, `plan first then execute`, `use opus to plan`, `deep plan`

**When to use:**

- Multi-step tasks with real complexity and non-obvious trade-offs
- Stakeholder deliverables where errors are expensive to undo
- Main conversation is on Sonnet or Haiku (not Opus — if already on Opus, this skill adds overhead without saving cost)

**When NOT to use:**

- Simple lookups, arithmetic, or single-step tasks
- When the main conversation is already on Opus

**Example:**

```text
/deep-plan refactor the authentication module to support OAuth2 alongside the existing session auth
```

**What happens:**

1. An Opus sub-agent produces a structured plan (file paths, decisions, risk flags)
2. The plan is shown to you for review
3. You approve or tweak it
4. The main (cheaper) model executes the approved plan

---

### 2. Terse Mode (`/terse`)

**File:** [terse-mode/SKILL.md](terse-mode/SKILL.md)

Answers your question with the minimum possible tokens — no preamble, no restating the question, no caveats, no follow-up offers. Applies only to the single message that triggered it.

**Triggers:**

- `/caveman`, `/terse`, `/short`, `/brief`, `/tldr`
- Natural language: `short answer only`, `just the answer`, `tldr`, `tl;dr`, `no fluff`, `terse please`

**Examples:**

| Input | Output |
| ----- | ------ |
| `/caveman 100+177+1324` | `1601` |
| `/terse what's the capital of Australia` | `Canberra` |
| `/short is 2026 a leap year` | `No` |
| `/terse current date function in SQL Server` | `GETDATE()` |

**Notes:**

- Terse means efficient, not hostile. Responses are plain, neutral, factual.
- If a request genuinely can't fit terse mode (e.g., a multi-step task), you'll get a one-line explanation to drop the trigger.
- Scope is one message only — the next message reverts to normal style unless re-triggered.

---

### 3. Verify Handoff (`/verify-handoff`)

**File:** [verify-handoff/SKILL.md](verify-handoff/SKILL.md)

Generates a self-contained verification prompt for a fresh Claude session to independently check a stakeholder deliverable against its source of truth. The fresh session verifies without inheriting any assumptions from the original session.

**Triggers:**

- `/verify-handoff`
- Natural language: `verify-handoff`, `create verification prompt`, `second-opinion prompt`, `hand off for verification`, `generate a handoff for a fresh session to verify`, `fresh-session verify this`

**When to use:**

- After producing any numeric deliverable going to stakeholders (decks, audit reports, campaign sizing, payroll summaries)
- Whenever a wrong number would be expensive to ship

**When NOT to use:**

- Personal drafts or exploratory analysis
- Anything that won't leave your hands

**What happens:**

1. Confirms the deliverable is stakeholder-facing
2. Gathers: deliverable path, source-of-truth path, scope of values to verify, and tolerance bands
3. Produces a structured verification prompt saved as `verify-handoff-{YYYY-MM-DD}-{slug}.txt`
4. You open a fresh Claude session, point it at the same folder, and paste the prompt
5. The fresh session writes a `verification-report-{YYYY-MM-DD}.md` with MATCHES, MISMATCHES, UNMAPPED values, and a PASS/FAIL verdict

**Example:**

```text
/verify-handoff
```

(Run this immediately after finishing a deliverable — Claude will ask for the paths and scope.)

**Default tolerances:** ±$1 for currency, ±0.1% for percentages, exact match for names and labels.
