---
name: align
description: Restate a problem I'm about to brainstorm or work on in a fixed seven-section brief — Problem, Expected Behaviour, Actual Behaviour, Steps to reproduce, Fix direction, Acceptance criteria, Open questions — grounded in code actually read, with unknowns marked and at most three questions back. Use when I say "/align", "align on this", "give me your understanding", "restate the problem", or at the start of any brainstorming/planning prompt before any plan or code. Read-only; never edits the repo.
argument-hint: [free text, a ticket id, a PR number, or nothing to use the last message]
---

# Align

Before brainstorming, planning, or coding, play the problem back in one fixed shape so I can
correct the understanding first. Read code, do not change it, do not plan the implementation
in detail.

## Input

The brief is built from, in order: the argument text, else the most recent user message that
describes the problem, plus anything it points at (a ticket, a PR, a file or route). If the
input names code, open it and cite `file:line`; never describe code from memory. An empty
search does not mean something doesn't exist — say what was searched.

## Output

Exactly these seven headings, in this order, each 1–4 lines, product language first and code
second. Nothing before the first heading, nothing after the last section.

**Problem** — Who is hurt and how, in one or two sentences. The user's words, tightened. If the
request is a feature rather than a bug, state the gap the user hits today.

**Expected Behaviour** — What should happen, from the user's point of view. One concrete
scenario, not a spec.

**Actual Behaviour** — What happens now, with the `file:line` that produces it when found. For
a feature: what exists today that is closest, or "nothing; <where the flow stops>".

**Steps to reproduce** — Numbered, minimal, from the product surface (page, route, API call).
For a feature, the steps that show the gap. If it can't be reproduced locally (prod data, a
flag, a database), say which step needs what.

**Fix direction** — The mechanism in two or three lines, not a plan: where the change lives,
what it reuses (name the existing helper/table/endpoint with its path), and the one thing that
is new. Lead with the reuse option. If two directions are live, give both in one line each and
say which you'd pick and why.

**Acceptance criteria** — Three to five checkable statements. Each one is observable by the
user or by a test, not "code is clean". Include the negative case (what must keep working) and
the operational one if relevant (flag, rollout).

**Open questions** — Always present. At most three, each one a decision only I can make and
that changes the fix direction or acceptance criteria. Everything smaller is stated as an
assumption inline in the section it affects ("Assuming X; say if not"). If nothing is open,
write "None" so it is clear the brief is complete rather than that the section was forgotten.

## Rules

- Mark anything not backed by code or the input as **Assumption** or **Unverified** inline.
  Never fill a section with a plausible-sounding guess presented as fact.
- No alternatives tour, no tradeoff essay, no implementation steps. Stop at direction.
- If the input is clearly not a problem (a question, a pure design discussion), say so in one
  line and offer to frame the underlying problem instead.
- After the brief, wait. Do not start planning or coding until I confirm or correct it.
