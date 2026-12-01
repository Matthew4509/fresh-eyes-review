# Fresh-eyes review

A tech debt and restructure review skill for Claude Code and other AI coding assistants. It steps back from a grown-up codebase and asks: *knowing what this app is now for, how would you build it if you started today - and what is actually worth changing?*

It reviews the design of the whole application - duplication, needless complexity, architectural weaknesses, docs that no longer match the code - and turns what it finds into a phased action plan. It saves the report in your project folder and never edits your code.

## What makes it different

Most audit prompts produce a long list of everything that could be better. This one is built to give a balanced, usable answer:

- **Learns the purpose first.** It reads your README and notes before judging any code, and opens the report with what it thinks the app is for.
- **"If starting today."** Describes the structure it would choose now, and which parts are worth moving toward step by step.
- **Keep and Leave alone.** Says what already works, and what looks wrong but is not worth touching.
- **Evidence or nothing.** Every finding cites a file and line, and is tagged **Confirmed**, **Risk** or **Opinion**.
- **No rewrite fever.** It recommends rewriting a part only when fixing it in place would clearly cost more.
- **Honest about coverage.** On big codebases it samples, and lists what it did not review.
- **A plan, not just a list.** Ends with what to do today, the rest grouped into phases, what each phase should make better and how you would see it, and the overall scope.

It is not a bug hunt or a security audit. Use a dedicated tool for those.

## The report

1. **Purpose** - what the app is for, as understood
2. **Keep** - what works well, and why
3. **Change** - up to 15 findings ranked by impact against effort, each with tag, evidence, fix, effort (S/M/L) and what must change first
4. **If starting today** - the structure it would choose now
5. **Leave alone** - not worth changing
6. **Not reviewed** - what it skipped or skimmed
7. **Action plan** - up to 3 things to do today, the rest in 2-5 phases (goal, items, "done when", size), the expected outcome of each (faster, more stable, safer, cheaper) with a sign to check, what not to do, and the overall scope

It is saved as `REVIEW-<date>-FRESH-EYES.md` in the project folder. The report and the reply both end with a one-line paste for picking the work up in a new thread.

## Install

### Claude Code (and other tools that read SKILL.md)

Copy the `fresh-eyes-review` folder into your skills folder:

- For all your projects: `~/.claude/skills/fresh-eyes-review/SKILL.md`
- For one project only: `<project>/.claude/skills/fresh-eyes-review/SKILL.md`

Then ask in plain words, for example:

> Step back and review the whole app's design. If you were starting it today, what would you do differently?

or type `/fresh-eyes-review`.

### Any other AI assistant

Open `PROMPT.md`, copy everything below the line, and paste it into a chat that can see your project's files.

`PROMPT.md` is `SKILL.md` without its header. If you change one, change the other.

## Which skill do I need?

Not sure? Paste this README's link into Claude and ask: *"Which of these fits my project, and in what order?"*

| You want to... | Use | What you get |
|---|---|---|
| Understand where the app has got tangled, and plan a clean-up | **fresh-eyes-review** (this one) | Design review, "if starting today", phased action plan. Reads only. |
| Find the bugs, security holes and data-loss faults before a release | [**deep-audit**](https://github.com/Matthew4509/deep-audit-skill) | Cold, test-first audit with a failing test for every fault. Light (reads and runs your tests) or heavy (starts the app and tries to break it). |

**A good order:**

1. **Shipping soon?** Run **deep-audit** light first and fix the release blockers.
2. **fresh-eyes-review** to see the shape of the app and get a phase plan.
3. Work through the phases, one per thread.
4. **deep-audit** heavy afterwards, to prove the restructure broke nothing and to catch what is left.

Also from the same author, just for fun: [roast-back](https://github.com/Matthew4509/roast-back) (Claude roasts you back) and [claude-code-beep](https://github.com/Matthew4509/claude-code-beep) (a sound when Claude finishes or needs you).

## Recommended model

Use the strongest model you can afford, with high effort or thinking. The review is a one-off judgement job, and its plan steers many sessions of work after it.

- **Claude Code:** Opus at high effort is the default. Medium effort, or Sonnet, is fine for a small app or for a re-run after a phase is done.
- **Very large or critical codebases:** the top model is worth the extra cost.
- **Avoid** small, fast models for this. They give generic findings.

## Safety

The skill is plain instructions: no scripts, no hooks, nothing that runs on install. It tells the assistant not to edit, create or delete files and not to commit. As with any skill, read it before you install it.
