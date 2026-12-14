---
# SPDX-License-Identifier: MIT
name: delete-comment
description: Work a repo's comment ratchet down - delete the comments its baseline still allows, moving what an excuse or a decision record holds into an issue or an ADR, and lower the baseline.
argument-hint: "[path ...]"
disable-model-invocation: true
---

# Delete comments

This skill works off a comment ratchet: a check that fails when a file holds more comments than a baseline allows, and a baseline that only goes down.

## First, read this repo's conventions

Read the `Comments` section of this repo's `AGENTS.md`/`CLAUDE.md` (at any heading level, such as `### Comments` under `## Code style`) and the ADR it points to, if any.
It names:

- how to list the comments the baseline allows: a command, or the baseline file itself when it lists them;
- the command that lowers the baseline after deletions, and the check that must pass afterwards;
- where a decision record goes: into an ADR, or, where the rules allow a local decision record, kept in place as a comment;
- what to leave alone, such as `// SAFETY:` proofs or vendored code;
- any replacement for a kind of comment, such as CLI help moved from doc comments into attributes, and how to check it;
- the batch to take when no paths are given, if not every comment the baseline allows.

Without such a section, find the ratchet itself (a comment check in the linter, the tests or a task runner, and its baseline file) and read its usage.
If the repo has no ratchet, stop and tell the user: nothing lists the comments or locks the deletions in.

Also read `GLOSSARY.md` and the ADRs, where the repo has them, so you recognise a decision that is already recorded.
Keep every working file in `.scratch/delete-comment/` and out of commits.

## 1. Inventory

The batch is the comments under the paths in `$ARGUMENTS`; without arguments, the repo's default batch, or every comment the baseline allows.
Leave out what the repo says to leave alone.
Save the batch as `.scratch/delete-comment/inventory.txt`, each comment with its file and the line it starts on; where the listing gives no line, find it in the file.
These line numbers are the ones every later step refers to.

Done when: the inventory holds every comment in the batch.

## 2. Sort

A run of comment lines on consecutive lines is one comment.
Read each with the code it sits on and the tests that exercise that code, then give it exactly one category:

- **Tautology**: repeats what the code or its tests already say: paraphrases the next line, narrates steps, labels a section, restates a name, type, signature, assertion or test data.
- **Stale**: says what the code or the world no longer does: an identifier that is gone, a limitation since fixed, a closed issue, a plan that did not happen, commented-out code.
- **Excuse**: licenses a shortcut in our own code that should be fixed rather than explained: a TODO, "for now", "until", a sleep papering over a race, acknowledged duplication, an unmeasured magic number, a test that cannot assert what it claims.
- **Decision record**: without it, a competent reader at that spot would "fix" deliberate code into a bug no test catches, or spend real time rediscovering why: a platform, tool or third-party quirk (with its source), an ordering or shared-state invariant, a measured number, a byte layout, a rejected alternative, a security reason.

Where the categories meet:

- Tautology or decision record: would a maintainer reading only the code and its tests likely break what the comment protects? If not, it is a tautology, however useful it reads. Behaviour a test pins needs no comment.
- Excuse or decision record: a workaround forced by a platform or a third-party tool, or a trade-off with a measured reason, is a decision record; a shortcut in our own design is an excuse.
- A comment that mixes kinds is split where its sentences separate, one ledger row per part. Otherwise it takes its most valuable part's category: decision record, then excuse, stale, tautology.

Settle by checking, not recalling: grep for an identifier a comment names, `gh issue view` an issue it cites, read the dependency's source or docs for a quirk it claims.

Record each comment as one row of `.scratch/delete-comment/ledger.md`: `<path>:<line> | <comment lines> | <first ~80 characters> | <category> | <destination> | <reason in at most 15 words>`.
The ledger is what the user reviews.

With more than about 150 comment lines in the batch, fan the files out by area to parallel read-only subagents.
Give each this step verbatim, the repo's `Comments` section and its own file list; each writes its own `ledger-<area>.md` and returns its excuses and decision records.

Done when: every inventory comment has a ledger row with one category.

## 3. Move what the comments know

- **Excuse**: where an open issue tracks the fix, name it.
  Otherwise draft one issue per root cause, however many comments excuse it, through the repo's draft gate (`docs/agents/issue-tracker.md` where there is one), as `.scratch/delete-comment/issues/NN-<slug>.md`.
  The body names the file and the enclosing function or job (line numbers drift), quotes the comment verbatim, and says what the code does instead, what that costs, and what done looks like.
  Publish the drafts only once the user approves them.
- **Decision record, where the repo keeps local ones**: keep it verbatim, in place.
  If it is a cross-cutting, hard-to-reverse trade-off, show it to the user as an ADR candidate with your recommendation; an approved candidate moves as below.
- **Decision record, everywhere else**: where an ADR already records it, mark the row `recorded`.
  Otherwise add it to the ADR whose decision it follows from, or gather it with the records that share its decision into a new ADR, in the style of the existing ones.
  Name the function or type it applies to, since the comment no longer sits beside it, and keep its sources and numbers.
  Number new ADRs in the order their pull requests will land.

Done when: every excuse row names an open issue or a draft, and every decision record row names its ADR or says `kept`.

## 4. Delete and lower the baseline

Delete every comment the ledger does not keep, and apply the repo's replacements, checked as it says.
Otherwise edit comment text only: code and string contents stay untouched, and a trailing comment loses only its comment part.
Leave each file valid (YAML block scalars, Python blocks), without a doubled blank line or one at the start of the file.
Then run the repo's formatter, the command that lowers the baseline, and the check.

Done when: the check passes, `git diff` changes nothing but comment text, the blank lines it leaves and the repo's replacements, and the baseline dropped by exactly the comment lines the ledger records as deleted.

## 5. Deliver

Run the repo's `## Code style` and `## Testing` gates and any completion checklist.
Commit with [`../commit/SKILL.md`](../commit/SKILL.md): one self-contained commit per area or per ADR, so each reviews on its own, stacked where they build on each other.
Each commit body tallies its categories and names its ADRs and issues; put the published issue numbers in the repo's reference trailers.
Open the pull requests with [`../github-pr/SKILL.md`](../github-pr/SKILL.md), with the labels `## Pull requests` asks for.

Done when: every deleted comment is in a pushed commit with an open pull request.

## Definition of done

Each item must hold with the evidence it names before you report done.

- [ ] The repo's `Comments` section, or the ratchet's usage, read; evidence: how the comments are listed, the lower and check commands, and where decision records go.
- [ ] Every comment in the batch has one ledger row and category; evidence: the count per category.
- [ ] Every excuse names an open issue or a draft, and no draft was published without the user's approval; evidence: the issue numbers and drafts.
- [ ] Every decision record is kept in place where the repo allows it, or found in an ADR; evidence: the ADRs touched, and the kept count.
- [ ] Only comment text deleted besides the repo's replacements, the baseline lowered by exactly the deleted lines, and the check passing; evidence: the baseline's totals before and after, and the check's output.
- [ ] Committed via the `commit` skill and the pull requests opened via the `github-pr` skill; evidence: the commit hashes and PR URLs.
