# Contributing to Jicho

Thanks for working on Jicho. This file is the organization-wide default; a repository's own
CONTRIBUTING.md takes precedence when it has one.

## Before you start

- Read the repository README and any AGENTS.md or CLAUDE.md in it: they hold the build, test and
  style rules for that repository.
- For anything larger than a small fix, open an issue (or comment on an existing one) first so the
  approach can be agreed before you write code.

## Branches and pull requests

1. Branch from `main`. Name the branch by kind: `feat/<topic>`, `fix/<topic>`, `docs/<topic>`,
   `ui/<topic>` or `ops/<topic>`.
2. Keep each pull request to one change. Small pull requests are reviewed faster.
3. Run the repository's tests and linters before you push, and say in the pull request what you ran.
4. Fill in the pull request template, link the issue and describe how you verified the change.
5. A maintainer reviews and merges. Do not merge your own pull request unless a maintainer asks.

## Rules that apply everywhere

- **The guard stays in code.** Do not move an allow, ask or deny decision into a prompt, and do not
  weaken a gate, an approval or an audit record without a maintainer's explicit sign-off.
- **No secrets.** Never commit credentials, tokens, keys, customer data or lab passwords. Use the
  deployment's secret store and the `*.example` files.
- **Authorized targets only.** Offensive tooling is for systems you have written authorization to
  test. Tests and examples use lab ranges and synthetic data.
- **Writing style.** Plain, direct English. No em dashes or en dashes: use commas, colons,
  parentheses or full stops, and a plain hyphen for ranges.
- **Commits.** Write a short imperative subject line and a body that says why. Reference the issue.

## Reporting security issues

Do not open an issue or a pull request for a suspected vulnerability. Follow
[SECURITY.md](SECURITY.md).
