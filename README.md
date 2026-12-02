# ai-toolkit

A personal library of skills, agents, and helper configs for AI coding
assistants. Each tool has its own folder, so each config stays in that
tool's native format.

The `claude/` skills require [Claude Code](https://claude.com/claude-code).
They are plain Markdown instructions that Claude Code loads and runs, with
no other runtime.

```
claude/     Claude Code skills (claude/skills/) and setup prompts (claude/prompts/)
copilot/    GitHub Copilot custom instructions and prompt files (empty placeholder)
grok/       Grok helper configs (empty placeholder)
gemini/     Gemini skill and extension configs (empty placeholder)
```

Design docs and implementation plans live in `docs/specs/` and
`docs/plans/` locally, and git ignores them. This repo tracks the
finished skills, not the working notes behind them.

## Skills

### pr-review

`claude/skills/pr-review` reviews a PR diff against a 10-factor
engineering rubric: architecture, correctness, security, performance,
error handling, tests, readability, concurrency, docs, and standards.

It starts one subagent per factor and merges their findings into one
report. Every subagent follows the rules in `shared-review-discipline.md`:

- Verify claims against the diff instead of trusting the PR description.
- Tag every finding with a severity and a confidence level.
- Flag new dependencies.
- Look for issues it missed before finalizing.

### pr-review-harden

`claude/skills/pr-review-harden` red-teams `pr-review`. Each run of
`/pr-review-harden` does two things:

1. It reruns the regression cases. These are cases `pr-review` missed
   before, and it must catch every one of them.
2. For each factor that hasn't plateaued, it writes one new adversarial
   case and runs `pr-review` against it. After repeated catches, that
   factor's difficulty goes up one level, to a maximum of level 3. The cap keeps the rubric from
   fitting itself to unrealistic tricks.

When `pr-review` misses a case, the skill proposes a fix to that factor's
file. It never applies the fix itself. See
`claude/skills/pr-review-harden/NOTES.md` for current status and the plan
for running it on a schedule.

## Getting started

Claude Code loads personal skills from `~/.claude/skills/`. That folder
is shared across all your projects and may hold other skills of your own.
Symlink each skill from this repo into it one at a time. Don't symlink
the whole folder, because this repo's git history would then pick up
everything else in `~/.claude/skills/`.

```bash
git clone https://github.com/kwiknick/ai-toolkit.git ~/Projects/ai-toolkit
ln -s ~/Projects/ai-toolkit/claude/skills/pr-review        ~/.claude/skills/pr-review
ln -s ~/Projects/ai-toolkit/claude/skills/pr-review-harden ~/.claude/skills/pr-review-harden
```

Claude Code finds skills when a session starts, so start a new session.
Both commands are then available:

```
/pr-review           # review a PR or diff against the 10-factor rubric
/pr-review-harden    # red-team pr-review
```

`/pr-review` needs a diff to review. Paste one, name a PR, for example
"review PR #42", or run it inside a repo with staged changes. It asks
when it can't tell what you mean.

`/pr-review-harden` takes no input. It tests `pr-review` and writes its
results to `claude/skills/pr-review-harden/runs/` and `state/` in this
repo.

To add a skill later, symlink that one skill into `~/.claude/skills/`.

## Rules for what goes in this repo

- No personal information, credentials, tokens, or internal hostnames.
- Nothing that reveals a specific employer's codebase, workflow, or
  business logic. Skills must work in any project.
- Before committing a new skill, scan it for anything specific to a
  company or person and generalize it.

## License

MIT. See [LICENSE](LICENSE).
