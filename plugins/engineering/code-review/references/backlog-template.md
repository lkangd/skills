# Backlog Entry Template

One file per deferred finding, written to `backlog_dir` (default `docs/code-review-backlog/`).
Filename: `<yyyymmdd>-<kebab-case-slug>.md`. Before creating a file, glob the backlog dir and
check for the same defect at that file or symbol. Update an existing entry in place. Preserve
its first-discovery `source`, `target`, and quoted code. Label any later evidence with its date
or review run and round. Backfill an older entry only when handling it and only from verifiable
records of its first discovery. Leave unknown details unspecified.

When an entry later gets fixed, flip `status: open` to `status: fixed` and add a `fixed:` date —
do not delete the file.

Use the completed round's result to fill the front matter. Keep both fields readable after the
local run directory disappears. Quote YAML strings containing punctuation or paths.

- `source`: record the review command (`/code-review` for normal mode or `/code-review:adversarial`
  for adversarial mode), the full `run_id`, and the one-based `round` where the issue first surfaced.
- `target`: describe the selected scope using the resolved `target.kind`, `refs`, and `paths`.
  For a committed change, give the full commit SHA or both full Git diff endpoints in order
  (base tree or commit, then tip). For local changes, include the round's captured `head`
  and scope: staged index, working tree including untracked files, or the specified paths.
  Include the comparison baseline when it differs from HEAD. For an adversarial follow-up,
  identify the original scope plus the cumulative local changes reviewed in that round.
  A null `head` means the round started with an unborn HEAD. Older results can omit this
  field. Use only verifiable historical values, never the checkout's HEAD at filing time.

```markdown
---
id: <kebab-case-slug>
status: open              # open | fixed | wontfix
severity: <critical|major|minor|nit>
found: <yyyy-mm-dd>
source: "<review command>, run <run_id>, round <N>"
target: "<scope and full Git identifiers from the discovery round>"
---

# <one-line title>

## Problem

<Describe the trigger and consequence. Give the repository-relative path and enclosing symbol
where applicable, and quote the few lines of reviewed code that show the defect. Line numbers
may supplement the excerpt. Keep enough context to recognize the issue after a rename or edit.
Do not save or commit the full diff for the backlog.>

## Why deferred

<Why it was not fixed in the review round: pre-existing / fix too large relative to the change
/ needs a decision from a human / touches code outside the review target.>

## Suggested fix approach

<A concrete sketch of the fix: which files change, in what direction, known constraints, and
what "done" looks like.>

## Recommended tools

<How to attack it efficiently: grep patterns, code-intelligence queries (e.g. find callers of
X), tests or commands to run to reproduce and to verify the fix.>
```
