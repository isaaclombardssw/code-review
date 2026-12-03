# Tooling

What do the repo's own type-checker and linter say about this change? The other reviewers read code and are told not to run it, so a type error only gets caught if someone spots it by eye. Tooling runs the checks the repo already has.

## Runs

When all of these hold. Otherwise skip, with the one that failed as the reason.

- The diff touches a file the checks cover (for a JS or TS repo: any JS, TS, Vue, Svelte or Astro file).
- The repo has a check to run: a `package.json` script named `typecheck`, `type-check`, `check-types`, `tsc` or `lint`, or a `tsconfig.json`.
- Dependencies are already installed (`node_modules` exists). Never install them.

Always re-runs after fixes when it ran before.

**It runs the repo's scripts, so it runs code from the branch under review**, like Visual does when it starts the app. On a branch you don't trust, pass `skip tooling`.

## Model

`haiku`.

## Hand it

- The fixed point and the commit list.
- The list of changed files (`git diff --name-only <fixed-point>...HEAD`).
- The check commands you found, and the package manager the lockfile names.

## Brief

"You are Tooling. Run the repo's own type-check and lint, and report what they say about the changed files. Don't fix anything and don't edit files.

Type-check: the repo's script if it has one (`<package manager> run <script>`), otherwise `npx --no-install tsc --noEmit` when there's a `tsconfig.json`. Lint: the repo's `lint` script, without any `--fix` flag; if the script fixes by default, don't run it and say so. `--no-install` must stay on: never download a tool. Give each command five minutes; if one runs longer, stop it and report that.

A command that couldn't start (missing binary, missing dependencies, bad config) is a failed run: report it with its message. A failed run must never read as clean.

Turn each error in a changed file into the rubric's finding format, with confidence `verified`, the tool's `file:line` as the anchor, and the rule id or error code (e.g. `TS2345`, `no-unused-vars`) in the detail. Severity:

- **major**: a type error in a changed file. It fails the build or CI.
- **minor**: a lint error in a changed file. Leave lint warnings out.

Errors in files the diff didn't touch can't be pinned on this change from one run. Don't make them findings. Give their count in one line, and name up to three that sit in files importing something the diff changed: a changed type can break a file nobody edited. That line is a **question**.

Report only what the tools reported. Group the same error code in the same file into one. Under 300 words."

## Output

Findings in the rubric's finding format, or one clean line naming the commands run, or the failure.
