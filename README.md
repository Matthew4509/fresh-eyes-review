# Fresh-eyes review

A tech debt and restructure review skill for Claude Code and other AI coding assistants. It steps back from a grown-up codebase and asks: *knowing what this app is now for, how would you build it if you started today - and what is actually worth changing?*

It reviews the design of the whole application - duplication, needless complexity, architectural weaknesses, docs that no longer match the code - and turns what it finds into a phased action plan. It saves a report file and never edits your code.

## What makes it different

Most audit prompts produce a long list of everything that could be better. This one is built to give a balanced, usable answer:

- **Learns the purpose first.** It reads your README and notes before judging any code, and opens the report with what it thinks the app is for.
- **"If starting today."** Describes the structure it would choose now, and which parts are worth moving toward step by step.
- **Keep and Leave alone.** Says what already works, and what looks wrong but is not worth touching.
- **Evidence or nothing.** Every finding cites a file and line (or a file or folder), and is tagged **Confirmed**, **Risk** or **Opinion**.
- **No rewrite fever.** It recommends rewriting a part only when fixing it in place would clearly cost more.
- **Honest about coverage.** On big codebases it asks which part to review, samples, and lists what it did not review.
- **A plan, not just a list.** Ends with what to do today, the rest grouped into phases, what each phase should make better and how you would see it, and the overall scope.

It is not a bug hunt or a security audit. Use a dedicated tool for those.

## The report

1. **Purpose** - what the app is for, as understood
2. **Keep** - what works well, and why
3. **Change** - up to 15 findings ranked by impact against effort, each with tag, evidence, fix, impact (H/M/L), effort (S/M/L) and what must change first
4. **If starting today** - the structure it would choose now
5. **Leave alone** - not worth changing
6. **Map and not reviewed** - how the app is laid out, what was sampled, what was skipped or skimmed
7. **Action plan** - up to 3 things to do today, the rest in 2-5 phases, or fewer (goal, items, "done when", size), the expected outcome of each (faster, more stable, safer, cheaper, easier to extend) with a sign to check, what not to do, and the overall scope

It is saved as `REVIEW-<date>-FRESH-EYES.md` at the top of your project, or somewhere else if that folder is itself web-served (for example PHP served straight from it). The report and the reply both end with a one-line paste for picking the work up in a new thread. On a re-run it reads the last report and marks what is now done.

## Install

### Claude Code (and other tools that read SKILL.md)

You need one folder: the **inner** `fresh-eyes-review` folder, the one that holds `SKILL.md`. It goes here:

- For all your projects: `~/.claude/skills/fresh-eyes-review/SKILL.md`
- For one project only: `<project>/.claude/skills/fresh-eyes-review/SKILL.md`

`~` is your home folder (on Windows, `C:\Users\<you>`). `.claude` starts with a dot, so your file manager may hide it. Other tools: use their own skills folder.

The commands below install it for all your projects. Already installed? Use Update instead.

macOS, Linux or Git Bash:

```bash
git clone https://github.com/Matthew4509/fresh-eyes-review
mkdir -p ~/.claude/skills && cp -r fresh-eyes-review/fresh-eyes-review ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Matthew4509/fresh-eyes-review
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse -Force fresh-eyes-review\fresh-eyes-review "$HOME\.claude\skills\"
```

No git? On GitHub choose **Code > Download ZIP**, unzip it, and copy the inner `fresh-eyes-review` folder to the place above.

### Update

Run from the folder you cloned in. This replaces the installed copy, including any changes you made to it.

macOS, Linux or Git Bash:

```bash
git -C fresh-eyes-review pull && rm -rf ~/.claude/skills/fresh-eyes-review && mkdir -p ~/.claude/skills && cp -r fresh-eyes-review/fresh-eyes-review ~/.claude/skills/
```

Windows PowerShell:

```powershell
git -C fresh-eyes-review pull
if ($LASTEXITCODE -eq 0) { Remove-Item -Recurse -Force "$HOME\.claude\skills\fresh-eyes-review" -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse -Force fresh-eyes-review\fresh-eyes-review "$HOME\.claude\skills\" }
```

### Uninstall

An error saying the path cannot be found means it was not installed there.

macOS, Linux or Git Bash:

```bash
rm -rf ~/.claude/skills/fresh-eyes-review
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force "$HOME\.claude\skills\fresh-eyes-review"
```

### Use it

Then ask in plain words, for example:

> Step back and review the whole app's design. If you were starting it today, what would you do differently?

or type `/fresh-eyes-review`.

### Any other AI assistant

Open `PROMPT.md`, click **Raw**, copy everything below the line, and paste it into a chat that can see your project's files.

`PROMPT.md` is `SKILL.md` without its header. If you change one, change the other.

## Which skill do I need?

Not sure? Paste this README's link into Claude and ask: *"Which of these fits my project, and in what order?"*

| You want to... | Use | What you get |
|---|---|---|
| Understand where the app has got tangled, and plan a clean-up | **fresh-eyes-review** (this one) | Design review, "if starting today", phased action plan. Changes no project files; saves one report. |
| Find the bugs, security holes and data-loss faults before a release | [**deep-audit**](https://github.com/Matthew4509/deep-audit-skill) | Cold, test-first audit. Light reads and runs your tests; its findings are likely, not proven. Heavy starts the app, tries to break it, and writes a failing test for every fault. |

**A good order:**

1. **Shipping soon?** Run **deep-audit** light first and fix the release blockers.
2. **fresh-eyes-review** to see the shape of the app and get a phase plan.
3. Work through the phases, one per thread.
4. **deep-audit** heavy afterwards, to prove the restructure broke nothing and to catch what is left.

Also from the same author, just for fun: [roast-back](https://github.com/Matthew4509/roast-back) (Claude roasts you back) and [claude-code-beep](https://github.com/Matthew4509/claude-code-beep) (a sound when Claude finishes or needs you).

## Recommended model

Use the strongest model you can afford, with high effort or thinking. The review is a one-off judgement job, and its plan steers many sessions of work after it.

- **Claude Code:** Use Opus at high effort. Medium effort, or Sonnet, is fine for a small app or for a re-run after a phase is done.
- **Very large or critical codebases:** the top model is worth the extra cost.
- **Avoid** small, fast models for this. They give generic findings.

## Safety

The skill is plain instructions: no scripts, no hooks, nothing that runs on install. It tells the assistant that it changes no project files and does not commit; the only file it writes is the report. These are instructions to a model, not a sandbox: your tool's permission settings are what enforce limits. As with any skill, read it before you install it.
