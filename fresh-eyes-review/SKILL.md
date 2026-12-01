---
name: fresh-eyes-review
description: Step back and review a whole application's design - technical debt, duplication, needless complexity, architectural weaknesses - say how you would structure it if starting today, and turn it into a phased action plan. Saves the report in the project folder; changes no code. Use when asked for a big-picture review, an architecture review, a tech debt review, a refactor plan, or "what would you do differently". Not a bug hunt or security audit.
---

# Fresh-eyes review

Report only. Do not edit or delete project files, and do not commit.
The one file you create is the report itself (step 5).

## 1. Learn what the app is for
Before judging any code, read the README, CLAUDE.md, the main plan, and the main entry points.
If there are many dated notes, plans or handoffs, read the newest few, not all of them.
Open the report with the app's purpose and main features in 3-5 lines. If the goals are unclear, say what you assumed.

## 2. Map it
Folders, layers, data flow, external dependencies, tests.
Skip third-party, vendored and generated code and build output.
On a large codebase, sample each area instead of reading everything, and list what you sampled.

## 3. Look for
- Duplicated code or logic that should live in one place
- Needless complexity: abstractions with a single user, dead code, unused config
- Architecture: tangled responsibilities, wrong boundaries, state kept in odd places
- Maintainability: unclear names, oversized files, risky code without tests
- Docs that no longer match the code
- Anything that will make the next feature harder to build

Every finding cites file:line and shows the evidence. Do not invent issues or recommend a change without a technical reason.

Tag each finding:
- **Confirmed** - you saw the problem in the code
- **Risk** - likely to cause trouble, not yet shown
- **Opinion** - a matter of taste or judgement

## 4. Report
Start with a short header: project name, folder, branch and latest commit (if it is a git repo), and what you did and did not do (read, ran, built).

1. **Purpose** - as you understand it
2. **Keep** - what works well, and why
3. **Change** - findings ranked by impact against effort; for each: number, tag, problem, evidence, suggested fix, effort (S/M/L), and what must change first (or "none"). List at most 15; name any others in one line each at the end
4. **If starting today** - the structure you would choose, and which parts are worth moving toward step by step
5. **Leave alone** - things that look wrong but are not worth changing
6. **Not reviewed** - areas you skipped or only skimmed
7. **Action plan** - turn the Change list into work, by finding number:
   - **Do today:** up to 3 items that are small, need nothing first, and pay off at once. For each, say what "done" looks like.
   - **Phases:** group the remaining items into 2-5 phases in dependency order. For each phase give a name, one-line goal, the items it covers, "done when", and size (S/M/L).
   - **Expected outcomes:** for **Do today** and each phase, what gets better and how you would see it. Use plain headings that fit: **Faster** (changes, builds, tests), **More stable** (fewer regressions, open faults closed), **Safer**, **Cheaper** (less code to read per change, fewer review loops), **Easier to extend**. Give a sign to check for each: a test that passes, a count that drops, a time that falls. Say how sure you are (likely or possible), and do not promise numbers you cannot back.
   - **Not doing:** items you recommend dropping or postponing, with the reason.
   - **Scope:** one paragraph on the total size of the work, and what the app gains when it is done.

   Keep the phases self-contained, so each can be run in its own thread or handed to a phase-planning workflow as it stands.

Prefer step-by-step refactors. Recommend rewriting a part only when you can show that fixing it in place would cost more.

## 5. Save it
Save the report in the project's root folder as `REVIEW-<YYYY-MM-DD>-FRESH-EYES.md`. If that name is taken, add `-2`, `-3` and so on. Do not commit it.

End the report, and your reply, with this, filled in, the line alone in its own `text` code block:

To pick this up in a new thread, paste this:

```text
<one sentence: what the next thread should do> - <Project name> - <full path to the project folder> - <report file name> - <one sentence: the main finding>
```

In the reply itself, before that line, give only: the main finding in one sentence, the **Do today** items, the phase names, and the expected outcomes in one line each. The detail lives in the report.

In the reply, link the report as a markdown link to its path relative to the project folder, so it opens with a click, and give its full absolute path on its own line in a code block, ready to paste into a file explorer.
