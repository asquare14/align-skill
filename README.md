# /align

A Claude Code skill that makes the model play a problem back to you before it plans or writes
any code, so you can correct its understanding while that is still cheap.

The brief always has the same seven sections, each 1–4 lines:

- **Problem:** who is hurt and how. For a feature, the gap the user hits today.
- **Expected Behaviour:** one concrete scenario from the user's point of view.
- **Actual Behaviour:** what happens now, with the file and line that produces it.
- **Steps to reproduce:** numbered and minimal, from the product surface.
- **Fix direction:** where the change lives, what it reuses, and the one new thing.
- **Acceptance criteria:** three to five checkable statements, including what must keep working.
- **Open questions:** at most three decisions only you can make. "None" if nothing is open.

The skill is read-only. It reads code and cites it, marks guesses as assumptions, and waits for
your go-ahead before any planning or coding.

## Install

One command downloads the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/align && curl -fsSL https://raw.githubusercontent.com/asquare14/align-skill/main/align/SKILL.md -o ~/.claude/skills/align/SKILL.md
```

Then start a new Claude Code session.

## Use

Type `/align` followed by the problem, a ticket id, or a PR number. With no argument it uses
your last message.

```
/align limit the number of photos a user can upload each week
```

Answer the open questions and correct anything wrong, then tell the model to go ahead.
