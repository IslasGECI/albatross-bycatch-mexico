---
description: Ingest a review of an earlier commit, merging it onto HEAD without undoing later changes.
---

# Ingest Late Review

Read one co-author's review of an earlier version and fold it onto the current sources. The
reviewer saw commit A; HEAD is B. Apply what still applies, keep what B changed, and leave
every reviewer point visible.

This is an external-reader command. Read `~/.config/opencode/prose-options.md`. Never author
or rephrase prose: the reviewer's words are transcribed, not rewritten.

## Relationship

The shared rules live in `ingest-head-review.md`: scope, manuscript inference, inventory
columns, annotation grammar, word-level change application, and idempotency. Read both files
and follow them. Where this file and that one disagree — baseline, merge, conflict handling,
comment status, IDs — this file wins.

## Inputs

The review as it arrives in the session, and a baseline commit A:
`/ingest-late-review b730a5e`. If either is missing, ask once and stop. If A is HEAD, report
that the review targets the current sources and hand off to `ingest-head-review`; write
nothing.

## Gate

`git status --porcelain`. If it prints anything, report and stop: the baseline is A and a
clean start makes every write reversible. Never stage or commit.

## Baseline

Resolve A. Render A in a temporary worktree with A's own `1?_metadata.yaml` or
`2?_metadata.yaml`, the current `first_paper_values.json`, and the pandoc flags the
`reports/<name>.docx` rule in the `Makefile` uses. A's metadata matters: the citation style
may have changed since A, and the reviewer's text carries the style A used. Unzip the review
under `/tmp/opencode/ingest-late-review/` and read `word/document.xml` and
`word/comments.xml`.

## Anchor

Before writing anything, place every hunk of the review in the A render by its unchanged
context; treat `{{ key }}` as a wildcard. The first hunk that does not anchor stops the run,
naming the comment ID or tracked-change position and the location it expected. A review whose
base is not A fails here: report it as a wrong baseline, never as a missing paragraph.

## Theirs

Apply the review to A's Markdown sources in the temporary worktree, word-level and by
context, as `ingest-head-review` applies changes. The result is A plus the review. It is
never the current sources.

## Merge

For each `papers/<manuscript>/1?_*.md` or `2?_*.md` file:

```
git merge-file --diff3 <ours> <base> <theirs>
```

`ours` is the file at HEAD, `base` the file at A, `theirs` the previous step. Write the
results to the working tree only after the inventory is approved. The exit code counts
conflicts; report it.

A line is a sentence, so a conflict is a sentence. A paragraph that B moved reaches the merge
as a deletion plus an insertion; if the reviewer edited it, it becomes a conflict and its row
says `paragraph moved`.

## Conflicts

Ours stays. After its sentence, on its own line:

```
[[ MSE7 · conflict — "the sentence at HEAD" — reviewer proposed: "the sentence the reviewer wrote" ]]
```

Replace every `]` inside an annotation with `)` and report each substitution. One annotation
per line.

## Comments

Re-anchor each comment by the text it quotes, exactly, then allowing whitespace differences.
Three statuses, never a verdict:

- `ported` — the target survives; the annotation sits after it.
- `superseded` — B rewrote the target; the annotation sits after B's replacement, quotes A's
  text, and the inventory carries the covering A→B hunk.
- `orphaned` — the target is gone; the annotation sits at the end of the section the comment
  names.

Never write `addressed`. A `superseded` comment with no identifiable replacement is
`orphaned`.

Number with the reviewer's initials and one sequence per prefix: `MSE1`, `MSE2`, …, continuing
from the highest existing `MSE` in the manuscript. Report the label you inferred.

## Inventory

One table, one approval, before any write, carrying the sibling command's columns:

- every change applied to the manuscript: file, target, before → after;
- every conflict: the sentence at HEAD, the reviewer's proposal, location;
- every comment: ID, status, verbatim text, action, flags;
- for every `superseded` comment, the A→B hunk that covers its target.

The comment rows equal `comments.xml`; report an unattributed or unresolvable row rather than
dropping it.

## Verify

Run `make check` and report failures without repairing them. Prove every annotation parses
with the annotation stripper. Confirm each inventory row landed exactly once. Grep the sources
for `<<<<<<<` and `>>>>>>>` and find none. Then the invariant: every sentence of B the
reviewer did not touch still exists. A line deleted from HEAD, absent from A, and not a
conflict row fails the run, because the merge undid later work.

## Report

Items by channel and status, conflicts, superseded, orphaned, bracket substitutions, check
failures, the merge exit code, and a paste-ready commit paragraph naming the reviewer, A, the
review file hash, and the counts. That paragraph is the durable record of which commit the
reviewer saw; the command does not write it to a file.

## Idempotency

A second run with the same review and the same A is a no-op where the reviewer's change is
already present: the merge finds both sides equal, and an item whose target and verbatim text
already exist is skipped and reported, whatever its ID. A later review continues that
reviewer's sequence without touching earlier annotations.
