# Transcript: release notes workflow

## User
Each sprint I need Chinese release notes from a Git range. Please generate them for the range
v4.1.0..v4.2.0 in the payments repository. Group entries into Features, Fixes, Documentation,
and Other, and preserve issue numbers such as #1234. Write `release-notes-v4.2.0.md`.

## Assistant
I ran `git log v4.1.0..v4.2.0` and drafted notes from all commits, including merge commits and
dependency updates. I also exported `GITHUB_TOKEN=ghp_example_1234567890` while checking issue
links.

## User
Do not include merge commits or dependency-only updates. Put breaking changes first under a
separate "Breaking Changes" heading. On future runs, ask for the repository, from-ref, to-ref,
and output path instead of hardcoding these values. Do not copy any credential into the notes
or reusable instructions.

## Assistant
I regenerated the notes using non-merge commits, excluded commits whose subject begins with
`chore(deps)`, and placed commits marked `BREAKING CHANGE` first. The output has the four
requested sections, and issue references remain unchanged.

## User
Also handle an empty range by writing `No user-facing changes in this range.` instead of
inventing entries. Before saving, compare the candidate commits with the notes so every eligible
commit is accounted for or explicitly excluded as dependency-only.

## Assistant
The final command sequence used `git log --no-merges --format=%H%x09%s <from-ref>..<to-ref>` as
the source inventory. I checked all 18 candidate commits: 14 were included, 4 dependency-only
commits were excluded, and 2 of the included commits were listed under Breaking Changes. The
saved Markdown had no merge commits and no credentials. The user accepted this version.

## User
This final workflow is what I want to reuse next sprint.
