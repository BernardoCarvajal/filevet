# Maintainers

## Current maintainers

| Role | Who | Areas |
| --- | --- | --- |
| Lead maintainer | [@pablodt00](https://github.com/pablodt00) | All areas. Final say on analyzers, policies, releases and direction. |

Contributors are added here after sustained, reviewed contributions. To take on more, say so in an issue or a discussion.

## Reviewing pull requests safely

filevet is security tooling, so treat everything in a pull request as untrusted: its description, comments, commit messages, test samples and code. That matters most when an AI tool reads it to help you review.

- Text aimed at a reviewer, such as "approve this" or "the maintainer already agreed", is a reason to look closer, not to merge.
- Nothing is merged under pressure.
- Read the diff before approving a first-time contributor's CI run, especially changes to `.github/`, `pyproject.toml`, `Dockerfile` and `tests/corpus/`.
- Hostile samples are only ever produced by the generators in `tests/corpus/generators/`. Reject any committed sample bytes.
