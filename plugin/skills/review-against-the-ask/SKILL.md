---
name: review-against-the-ask
description: Before handing in a CommitCycle task, has a fresh subagent read only the diff against the base and the task's four answers, and report what is missing or partial, what goes beyond the ask (above all into a non-goal), and what looks done but is wrong, each finding quoting the spec line it answers to; then writes the merge-danger call. Use when the work on a task is finished and the hand-in note is next ("cycle submit", "cc_submit", "hand it in", "is this what was asked?"). Not a gate, and not a code-quality or style review.
---

# Reviewing the work against the ask

The agent that did the work is the worst reader of its own diff: it reads what
it meant to write. A subagent that never saw the session reads only what is
there. So before the hand-in, start a fresh one, give it the diff and the spec
and nothing else, and put what it reports on the ticket as it reported it.

It answers one question: **does this diff do what the four answers asked, and
only that?** Not whether the code is well written. That is a different review,
and mixing the two buries the finding that matters under ten that do not.

## The two inputs, and only those two

1. **The diff against the base.** Commit first, then give the subagent the
   command to run, not your summary of the changes:

   ```
   git diff <base>...HEAD        # standing on the task's branch
   git diff <base>...<branch>    # from anywhere else
   ```

   `<base>` is the commit the branch left the trunk at. On the branch, it is
   the one `cycle verify` names on its first line, the base the close will
   use. From elsewhere, it is `git merge-base <trunk> <branch>`, where `<trunk>`
   is the default branch as you have it (`origin/main`, say) and `<branch>` is
   the one `cycle show <id>` names. Use three dots, so the trunk's own later
   commits are not counted as this task's work. If the subagent cannot run
   commands, paste the output instead.

2. **The task's four answers**, verbatim: `cycle show <id>` prints the goal,
   the non-goals, the risky areas and the acceptance criteria (over an MCP
   connector, `cc_status` with the `task_id` returns the full record). Paste
   them as printed. The criteria print as bullets, so number them 1, 2, 3… in
   the order printed. That is the numbering the hand-in's `## Criteria` uses,
   so a finding and its evidence line refer to the same criterion.

Leave everything else out: this conversation, your plan, your draft of the
hand-in, which parts you are unsure of, the playbooks. Each of them tells the
reviewer what to think before it has read the diff, and a review that agrees
with its author because it was briefed by the author is worth nothing.

In Claude Code that is the Task/Agent tool with a new general-purpose subagent.
With no subagent tool, look for a fresh headless session with no tools to start
from outside the repository instead (`claude -p --tools ""`, with the brief, the
spec and the diff on stdin). If a headless session exists but you may not start
one (it calls an outside API this setup does not allow), take the next option
and say so in the section. Failing both, review the diff yourself and open the
section with "Not a fresh reviewer". The note must never imply a fresh reviewer
that did not exist.

## What to ask it for

Brief it in your own words, along these lines:

> You are reviewing a diff against the task it was written for. You have not
> seen the work being done; read only the diff (run the command below) and the
> spec. Report three kinds of finding:
>
> (a) **missing or partial**: an acceptance criterion, or part of the goal, the
> diff does not deliver, or delivers only in part;
> (b) **beyond the ask**: a change no line of the spec asks for. Check every
> non-goal one by one; anything that touches a non-goal comes first;
> (c) **implemented but wrong**: a change that answers a criterion on its face
> but does something other than what the line says.
>
> Every finding quotes, in quotation marks, the line of the spec it answers to
> (for (b), the non-goal it crosses, or the goal it goes past) and names the
> file. Do not comment on style, naming or code quality. If a category has no
> findings, say so; do not invent one. Plain bullets, no headings, under 400
> words.

The three letters are the categories, and the format is one finding per bullet:

```
- (a) "<the criterion, quoted>" — <file> — <what is missing>
- (b) "<the non-goal it crosses>" — <file> — <what was done>
- (c) "<the criterion, quoted>" — <file> — <how it differs from the line>
- (c) none
```

Bullets and not headings for a reason: the board reads the note's headings, and
a reviewer's "### Beyond the ask" is the same words as the note's own section.
The parser keeps a sub-heading inside the review, but a flat list is what reads
cleanly in the console.

## What to do with the report

Paste it under `## Review against the ask` in the hand-in note, unedited and in
its order, after one line naming who actually reviewed it and what they
reviewed (the base commit and the diff command). Say which reviewer it was: a
fresh subagent, a fresh headless session, the agent that did the work, or
another agent that did not do the work. Do not rerank the report, soften it,
or drop the findings you disagree with: disagree beneath the finding, marked
as yours.

When a finding makes you change the code, change it, commit, and run a **new**
subagent on the new diff — the old one has now seen an argument. Paste the last
report, and say in one line what the earlier one found and what you did about
it.

## Merge danger

Beside the review, and written by you, since it is a judgment about
consequences rather than a reading of the spec:

```
## Merge danger
- <One-way | Two-way> door: <why>
- Blast radius: <one word> — <who or what breaks if this is wrong, and how they would notice>
```

- **One-way door**: merging it cannot be fully taken back by a revert. A
  migration or a data rewrite, a deletion, a published contract other code or
  other people build on (an API shape, `packages/contracts`, a CLI flag), a
  release that has reached users' machines, mail that has been sent.
- **Two-way door**: a revert of the merge restores the previous state and
  leaves nothing behind. Most console views, docs and copy are here.
- **Blast radius**, in a word and then its ramifications: `none`, `docs`,
  `console`, `board`, `agents`, `every repository` (the hook and the plugin run
  in all of them). Say how far it reaches, not how likely it is to break.

When unsure which door, call it one-way and say why. A reviewer can relax a
cautious call; a confident wrong "two-way" is the one that reaches production.

## The line this does not cross

Neither section is a gate. Nothing refuses a submit or a close over a finding
or a one-way door, and nothing should: the review informs the person who
merges. The board calls no model — it only reads these headings out of the
note; the review runs here, in your harness.

## Credit

Adapted from Matt Pocock's skills (github.com/mattpocock/skills, MIT license):
the Spec axis of its `code-review` skill — a separate reviewer for the spec,
missing requirements, scope creep and wrong implementations, each quoting the
spec — and the Merge Danger section of its `pr` skill. The wording, the
CommitCycle inputs and the hand-in headings are this project's own (CC-1358).
