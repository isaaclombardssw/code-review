# Code Review

Reviews a diff with a panel of specialist sub-agents, then gives you one recommendation: what to fix before merge, and what to raise as comments.

Spec, Standards and Correctness always run. A secrets scan runs whenever `gitleaks` is installed. Security, architecture, static analysis, tooling (type-check, build and lint for JS, TS, Python, shell and .NET) and visual reviewers join when the diff earns them. The main agent can also write up to 5 ad hoc reviewers for questions specific to your change. A separate agent then tries to disprove every Critical and Major finding before you see it.

## Install

In Claude Code:

```
/plugin marketplace add joshbermanssw/code-review
/plugin install code-review@code-review
```

Then run `/code-review:code-review <base branch>`.

For other agents, use `npx skills add joshbermanssw/code-review`.

## Requirements

- `git`, Python 3 and Node
- `gh`, for reading and commenting on GitHub PRs
- Optional: the Azure CLI (`az`), signed in, for Azure DevOps PRs. The review runs the same there, reads the PR and its linked work items, and never posts: it prints the comments for you to paste.
- Optional, for Python and shell diffs: `ruff` and `shellcheck` on your PATH (`brew install ruff shellcheck`). Skipped when missing.
- Optional: [gitleaks](https://github.com/gitleaks/gitleaks) on your PATH (`brew install gitleaks`), for the secrets scan. The skill never downloads it, and skips the scan when it's missing.

Some reviewers download and run third-party tools through `npx`, each at a fixed version (see Tools and versions): the static analysis reviewer runs [fallow](https://github.com/fallow-rs/fallow), and the visual reviewer runs [Playwright](https://playwright.dev) and starts your app on a spare port. To turn them off for a run, pass `skip visual`, or remove `reviewers/fallow.md` and its roster row.

## Tools and versions

Every outside tool a reviewer runs, and what fixes its version. Nothing runs at `latest`.

| Reviewer | Tool | What it finds | Version |
|---|---|---|---|
| Fallow | [fallow](https://github.com/fallow-rs/fallow) | New circular dependencies, boundary violations, complexity, duplication, unused code and dependencies, styling drift | `fallow@3.49.0`, downloaded by `npx` |
| Secrets | [gitleaks](https://github.com/gitleaks/gitleaks) | Keys, tokens and passwords in the commits under review | Your installed copy, 8.19.0 or later. Tested with 8.30.1. Never downloaded |
| Tooling | JS and TS: the repo's own type-checker and linter | Type errors and lint errors in changed files | Whatever the repo's lockfile pins. Never downloaded |
| Tooling | Python: [ruff](https://github.com/astral-sh/ruff), plus mypy or pyright when the repo configures one | Lint and type errors in changed files | The repo's `.venv` copy if there is one, otherwise your installed ruff, 0.5.0 or later. Never downloaded |
| Tooling | Shell: [shellcheck](https://www.shellcheck.net) | Bugs and parse errors in changed scripts | Your installed copy, 0.6.0 or later. Never downloaded |
| Tooling | .NET: `dotnet build` | Compiler and analyzer errors | Your installed SDK, at the version the repo's `global.json` asks for. Packages must already be restored |
| Visual | [Playwright](https://playwright.dev) | Nothing by itself: it takes the screenshots Visual reads | The repo's own if it has one, otherwise `playwright@1.65.1`, which also fixes the Chromium build |
| Security | Cloudflare's [security-audit](https://github.com/cloudflare/security-audit-skill) | Guidance for the Security reviewer, not a scanner | Vendored at commit `c1c8a8c`, see `skills/security-audit/SOURCE.md` |

To move a version, change it in the reviewer's file and in this table in the same commit. Pick a release that has been public for at least a week.

Only downloaded tools can be pinned to one exact version. A tool the skill doesn't download is fixed by the repo's lockfile where the repo has its own copy, and otherwise has a minimum version. Either way, the report's Coverage line names the version that ran.

Two reviewers run code from the branch under review: the visual reviewer starts the app, and the tooling reviewer runs the repo's own type-check and lint scripts, or `dotnet build`, with the dependencies already installed. Its ruff and shellcheck checks only read files. On a branch you don't trust, pass `skip visual skip tooling`.

## Your own standards

Keep what reviewers have taught you in a folder outside any repo: `~/.claude/standards`, or wherever `CODE_REVIEW_STANDARDS` points. Give it a `README.md` that says which file covers which kind of file (`typescript.md`, `css.md`, `pull-requests.md` and so on). The Standards reviewer reads the files that fit the diff, and Spec reads the one about pull requests. A standard the repo documents itself always wins. The skill never writes to this folder.

## The report

```
Request changes: phone users can't delete files with long names.

Before Merge:
- [Major] The Delete button can't be reached on a phone. ...

Raise as Comments:
- [Question] Should links expire? ...

Coverage: Spec and Correctness came back clean. Security was skipped: the diff is UI only.
```

It leaves out nits, and any Minor that isn't worth holding the merge for. Nothing goes on a PR unless you ask, and then only as inline comments and suggestions.

## Ledger and dashboard

Each review saves a small JSON record: reviewer names, counts, tokens and time, never finding text or code. Records stay on your machine, in `~/.code-review-ledger`. To keep them somewhere else, set `CODE_REVIEW_LEDGER`.

To see which reviewers find real problems and what they cost, open `reviews.html` in the ledger folder. It rebuilds after every review.

## Licence

MIT. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the work this builds on.
