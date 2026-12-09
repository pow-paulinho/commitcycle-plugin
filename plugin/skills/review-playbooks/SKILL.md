---
name: review-playbooks
description: Reviews a repository's CommitCycle playbooks (.zones/playbooks/*.md) bullet by bullet and proposes one verdict for each — keep, make it a check, merge, or retire — with the evidence behind it, written as a proposals file the owner accepts or rejects line by line. Use when someone asks to review, prune, audit, clean up, deduplicate or slim down the playbooks, asks which playbook lessons should become lint, CI, hook or CLI checks, or says a playbook has gone stale or grown too long. It proposes and never applies — no playbook is edited.
---

# Reviewing playbooks

The feed appends: each close may add one bullet, and nothing rewrites one. The
same rule says rewrites are what reviews are for (CommitCycle's playbook
contract, Rule 4: decision D-45 rev 3 in the CommitCycle repository). This is
that review. Without it a playbook only grows. Stale lines stay, because adding
one felt safe and removing one felt risky. Lessons that a script could enforce
get re-read by every agent instead. And the same incident ends up told in three
files.

## The line this does not cross

- **It proposes; the owner decides.** This is the same line CommitCycle's
  challenger holds (D-46 there): a review never writes a playbook claim. The owner accepts or
  rejects each row, and a task the owner files applies what was accepted.
- **It writes one file: the proposals file.** It does not edit
  `.zones/playbooks/**`, build the checks it proposes, change `cycle feed`, the
  playbook format or a decision row.
- **In a repository with `.zones/zones.yml`, writing that file is a change**, so
  it needs a task first. The start-work-inside-cc skill files one. A review
  touches no protected zone.

## The unit, and when it is done

- **One verdict per bullet.** A bullet is a top-level list item in a playbook's
  body, in any section: *What an agent must know*, *Known gaps*, *Feed rule* or
  an extra section. Nested items belong to the bullet above them. Table rows
  and prose paragraphs are not bullets. When one of them is stale, record it
  under cross-cutting findings, not as a verdict.
- **`.zones/playbooks/README.md` is the generated catalog**, not a playbook, so
  it gets no verdicts.
- **Every bullet gets an id**, `<topic>#<n>` in file order, plus its line number
  at the commit you reviewed, so the owner can find it.
- **Done means the counts match.** For each playbook, the number of verdicts
  equals the number of bullets, and every row carries the evidence its verdict
  requires. Count both before you hand in.

## The four verdicts

| Verdict | When | The row must carry |
|---|---|---|
| **keep** | The bullet changes what an agent does in this repository, and it is still true. | What it prevents (its task or decision) and one spot-check showing it still holds: a file and line, a test, a record. A keep may also rewrite a stale clause, named with its evidence, as long as the lesson survives. |
| **make it a check** | The lesson is mechanical: a fixed pattern, a banned import or command, a file that must or must not exist, two values that must agree, a step anyone could forget. Prose every agent re-reads is the costliest and least reliable place to keep it. | **The check**: what it asserts. **Where it runs**: lint, a CI step, a unit-test sweep, the hook, a CLI command or `cycle doctor`. **The observed failure** it answers: a task or a decision. **What exists already**: in order of preference, wire it, extend it, or build it. Then say what the bullet shrinks to. |
| **merge** | The same meaning is already held somewhere else: another bullet, in this playbook or another, or always-loaded context (AGENTS.md, CLAUDE.md). | Where the other copy is and the meaning they share. Which copy keeps it, and what moves across. Prefer the always-loaded copy, then the playbook whose discipline owns the meaning, then a cited copy over an uncited one. A later bullet that corrects an earlier one merges into the bullet it corrects. |
| **retire** | The bullet is stale or a no-op. **Stale**: the code, a decision row, a task's state or a later bullet contradicts it. **No-op**: it changes nothing an agent would do anyway, or the agent meets the same lesson on its path (see *Keep or retire* below). | For stale, the file and line, decision row or task record that shows it. For a no-op, where on its path the agent already gets the same thing. If staleness cannot be shown, the verdict is keep: never retire on a hunch. |

### Keep or retire, when the lesson is already written down somewhere

This rule takes precedence over everything else in this skill about comments,
tests and checks. Ask one question: **does the agent meet this lesson on its
path, at the moment it would act on it?**

The path is what the task puts in front of the agent anyway:

- the output of the commands it runs;
- a refusal's own text;
- the file it is changing, and that file's tests.

Then decide:

- **Met on the path: retire, as a no-op.** It makes no difference whether the
  reason is also spelled out there. A fix that speaks for itself at the moment
  of need, such as a guard that prints the cure first or a summary line that
  states its own basis, needs no prose.
- **Met only off the path: keep,** because the bullet is what gets the lesson
  to the agent. The common case is a rule that applies beyond the one place it
  was fixed (the next runner, the next rule, the next payload), but is written
  down only in a comment or a test at that place. Rewrite such a bullet to lead
  with the general rule rather than the incident.
- **Meant to survive in another bullet: merge, not retire.**

Both halves can sit in one bullet. When they do, the verdict follows the half
that must survive, and the action drops the other half.

## Steps

1. **Learn the shape, and find the always-on playbooks.** Read the catalog and
   one playbook in full: frontmatter, then *What an agent must know*,
   *Critical decisions*, *Known gaps, honestly* and *Feed rule*. Then find any
   playbook loaded on every task, typically pointed at from AGENTS.md instead
   of declared in `topics[]`. Its context cost is paid on every task, so a
   no-op or a duplicate there costs the most. Weigh those first and say so in
   the rows.
2. **Enumerate before judging.** List every bullet with its id and line. A
   short script over the `- ` lines outside the frontmatter does this; indented
   `  - ` lines belong to the item above. Write the counts down, because they
   are the completion check.
3. **Read each playbook whole, then judge its bullets.** Merges only show up
   across bullets, and a correction often sits far below the bullet it
   corrects.
4. **Verify, never recall.** For every claim that names a file, a command, a
   count, a task's state or a decision, open the source:
   - task states: the record under `.zones/tasks/`, or the board;
   - decisions: the decision log;
   - code: grep for the function, flag or path the bullet names.

   A count or a version in a bullet is a cache, so check it. When the decision
   log and the code disagree, the bullet is not where that gets settled: flag
   it for the owner.
5. **Look for the check that already exists before proposing one.** Look in
   the package scripts, the CI workflow, `cycle doctor` (and which of its modes
   CI actually runs), existing sweep tests, the hook's tests and the build
   scripts.
   - If a check exists but nothing runs it, the finding is *wire it*, not
     *build it*.
   - If a check exists and runs, apply *Keep or retire* above. When the
     check's failure tells the agent what the bullet says, the bullet is a
     retire. It is a keep only when it carries a lesson that reaches beyond the
     place the check covers.
6. **Do a pass across playbooks.** Look for the same incident or rule told in
   two files, a topic bullet that repeats the always-on playbook or AGENTS.md,
   and a task cited as pending that is done.
7. **Write the proposals file**, `docs/reviews/<date>-playbooks.md` unless the
   owner names another place. It holds:
   - a header: the reviewed commit, the scope, what each verdict means, and
     how to accept;
   - a summary table of playbooks against keep, check, merge and retire, with
     totals;
   - one table per playbook with an empty Decision column;
   - every proposed check collected in one list;
   - cross-cutting findings: tables, prose, feed rules nobody feeds, and
     naming drift.
8. **Check the file, then hand it over.** Re-count the rows against step 2.
   - Every check row names the check, where it runs, the failure it answers
     and what exists today.
   - Every retire row cites its evidence.
   - Every merge names a target that is itself kept.

   Nothing else changes.

## What a good row looks like

- **retire**: "*X is the next migration*". Stale: X's record is Done and three
  later migrations exist in the migrations directory.
- **make it a check**: "*do not import the experimental builtin directly*".
  - Check: a sweep over the source tree that fails on that import outside the
    one adapter file.
  - Where: CI unit tests.
  - Answers: the task whose test file silently failed to load.
  - Exists: a sweep already walks the same tree for raw database access, so
    extend it.
- **merge**: "*the feed offer prints and never prompts*", from a topic
  playbook, merges into the always-on playbook's bullet that says the same.

Weak rows read like "retire: probably outdated" or "make it a check: add a lint
rule". Both are guesses with no evidence, and the owner cannot accept a guess.

## Where this comes from

The ideas are adapted from Matt Pocock's skills
([github.com/mattpocock/skills](https://github.com/mattpocock/skills): `retro`
and `writing-for-agents`; MIT License, © 2026 Matt Pocock):

- a mechanical lesson belongs in a deterministic check, not in prose;
- a check that exists but is unwired is the finding, before a new one;
- always-loaded context should point to material, not carry it;
- instructions that do not change behaviour (no-ops), and stale layers kept out
  of caution (sediment), are worth hunting;
- each meaning should live in one place.

CommitCycle's own parts are the four verdicts, their evidence rules, the
bullet-level completion bar and the propose-only line.
