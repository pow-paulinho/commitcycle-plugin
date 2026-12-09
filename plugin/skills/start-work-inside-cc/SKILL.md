---
name: start-work-inside-cc
description: Files and scopes a CommitCycle task before touching anything, whenever someone asks for work in a repository that uses CC and no task is active. Use at the START of any request that will change files — "add a login page", "fix this bug", "refactor the parser", "can you update X" — in a repository containing .zones/zones.yml. Not for questions, reading, or explaining, and not when a task is already running.
---

# Starting work inside CommitCycle

This runs before the work, not after the refusal. The hook will deny a write
with no active task, and being told no is a worse way to learn the rule than
having the task already there.

## Whether this applies at all

Three checks, in this order, and each one that fails ends it silently:

1. **`.zones/zones.yml` exists.** No zone map means this repository never
   installed CommitCycle, and a plugin that spoke up anyway would be noise in
   every unrelated project on the machine — the exact thing the hook was fixed
   to stop doing.
2. **The request will change something.** Reading, explaining, answering a
   question about the code: none of that needs a task. Do not file one for
   "what does this function do".
3. **No task is already active.** Run `cycle status`. A branch named
   `task/CC-x-…` with a live grant means the person is already inside one —
   continue the work, do not file a second.

If all three hold, do not edit anything yet.

## What to do

Say what you are about to do in one line — *"this repository uses CC, so I'll
file the task first"* — and then:

**File it.** One line, the person's own words. `cc_intake` if the board is
reachable, and it lands in Triage without starting anything.

**Draft the four answers, and settle them in rounds.** `cc_interview` gives you
something to draft against. Through the plugin's own server, it returns a draft
the board has already checked against the real zone map. Through the hosted
connector, it returns a brief with this board's zone map, and you write the
draft. Either way the answers belong to the person, and every one is a
suggestion they can take, edit, or replace:

- what it should do
- what it must NOT do — the field that prevents most accidents
- which risky areas it touches
- how we will know it worked

They depend on each other. What it should do comes first. What it must not do
and which risky areas it touches both follow from that, and how we will know it
worked follows from all three. Put them to the person in rounds, not as one
block. Each round:

1. **Asks only what can be answered now**: every question whose prerequisites
   are settled. A question that depends on an answer still open waits for a
   later round.
2. **Numbers its questions**, so a reply can name one.
3. **Recommends an answer to each**, worded so a plain "yes" accepts it. "Yes"
   takes the whole round. A reply like "2: also leave the admin page alone"
   changes that answer, and the rest stand. A changed answer reopens whatever
   depended on it.
4. **Looks facts up instead of asking for them.** Which files hold the code,
   which zone a path falls in, what the tests already cover: read the codebase,
   or send a subagent, and say what you found. Ask only what is the person's to
   decide.

Keep going until nothing is left undecided. There is no limit on rounds or on
questions. A round can be plain text or whatever question tool your client has,
because the numbers and the recommendations are what matter. (The rounds are
adapted from the grilling skill in mattpocock/skills, MIT.)

**A task with no zone and nothing unknown keeps one round.** Put all four
answers in it, each with your recommendation, and one "yes" settles them. That
is the thirty-second path, and the rounds must not stretch it.

Never save the draft as it stands. Each answer is chosen or accepted by the
person before `cc_scope`, and a spec nobody corrected is the one that gets
argued about at the end. If there is no board configured, no task can be filed
or started — say so, point to setting the repository up, and change nothing.

**Save it with `cc_scope`, then start it with `cycle start <id>`.**

## The line this does not cross

`cycle start` is the gate, and the gate is the person's call — it is what issues
the grant that opens a protected area. Run it when they say to, and if it
refuses, read the refusal out and stop. A high-risk zone needs its owner, and
the answer arrives in this session (`cycle requests`). **Do not offer to remove a
zone, widen one, or work around a block.** An agent proposing that is worse than
the block it is avoiding, and it is the exact failure this product exists to
catch.

## What the plugin already tells you

Three hooks hand you context without being asked (CC-1347): before your first
Read of a file, the tasks that wrote it and what differed from their ask; on each
request, up to three related tasks; and after compaction, the active task's spec.
Read them before changing the code they describe — a related task may already have
done, or decided against, what you are about to do.

## Handing it in

When the work is done, your final report goes on the ticket, not only in this
chat. Hand in with `cycle submit --note "<report>"` (or, over the hosted connector, `cc_submit`
with `note`), and write the report under these headings — the board reads them into
the reviewer's checklist:

```
## Done
- what changed
## Beyond the ask
- anything done that was not asked for
## Different from the ask
- where the work went another way, and why
## Verification
- how it was checked
## Review against the ask
- what a fresh subagent, given only the diff and the four answers, found
  missing, beyond the ask or wrong, each quoting the spec line, pasted as-is
## Merge danger
- one-way or two-way door, and why
- blast radius in a word, and who or what breaks if it is wrong
## Criteria
1. evidence for the first acceptance criterion
2. evidence for the second
```

Before writing it, commit and run the `review-against-the-ask` skill: it says
how to brief the subagent and how to call the merge danger. Neither section is a
gate — they inform whoever merges.

Pass `--pr <url>` once the pull request exists. If you forget the note, your
last reply is attached instead (the plugin keeps it on every stop), so end the
task with the report itself rather than a one-line "done".

## What good looks like

> **Them:** add rate limiting to the signup endpoint
>
> **You:** This repo uses CC, so I'll file the task first — one moment.
> Filed CC-91. The signup route is outside every zone and nothing about it is
> unclear, so it's one round. My recommendation is under each:
>
> 1. **What it should do:** limit signup attempts per IP and per address, and
>    answer 429 with a retry hint?
> 2. **What it must NOT do:** leave the login path alone, and add no dependency?
> 3. **Risky areas:** none? It all stays in the route.
> 4. **Done when:** the eleventh attempt in a minute is refused, and a test
>    proves it?
>
> "Yes" takes all four, or give me a number and the change.
>
> **Them:** yes
>
> **You:** Saved to CC-91. Shall I start it?

One round, one "yes", thirty seconds, and the work is on the record before a
file changes. That is the whole trade this product asks for.

When something really is open, it takes more rounds, but only as many as it
needs:

> **Them:** let people export their invoices as CSV
>
> **You:** Filed CC-92. The invoice code is in `billing/`, inside the `billing`
> zone, so this takes a few rounds. The goal first:
>
> 1. **What it should do:** a CSV of the person's own invoices, from the
>    invoices page, with the same columns as the table?
>
> **Them:** yes, but only paid ones
>
> **You:** Paid only. Next:
>
> 2. **What it must NOT do:** no change to how invoices are computed or stored?
> 3. **Risky areas:** `billing`, read only, since the export writes nothing
>    there?
>
> **Them:** yes
>
> **You:** Last one:
>
> 4. **Done when:** the CSV holds exactly the paid invoices the page lists, no
>    unpaid ones, and a test pins both?
>
> **Them:** yes
>
> **You:** Saved to CC-92. Shall I start it?
