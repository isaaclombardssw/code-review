# Standards

Does the code follow this repo's documented standards and your own learned ones, and does it smell?

## Runs

Always.

## Model

`sonnet`

## Hand it

- The diff command and commit list.
- Every file in the repo that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list. Also check `CLAUDE.md`, `AGENTS.md` and lint/format configs for stated rules.
- The personal standards that fit this diff, if the folder exists (see below).
- The smell baseline below, pasted in full.

## Personal standards

Rules you've learned from past reviews, kept outside any repo so they follow you: the folder `$CODE_REVIEW_STANDARDS`, or `~/.claude/standards` if that isn't set. No folder means none; say nothing about it.

- Read its `README.md` first. It says which file covers which kind of file, and how each is laid out.
- Hand over only the files for the kinds of file in the diff, plus any the README says always apply, with their paths.
- A file may hold sections for one repo only. Tell the reviewer which repo this is (`git remote -v`), so it reads the sections that match and skips the rest.
- **The repo overrides.** Where a documented repo standard and a personal one disagree, the repo's wins.

The reviewer only reads these files. Adding to them is not this skill's job.

## Smell baseline

A fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation, and never above **Minor**. Skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

## Brief

"You are the Standards reviewer. Report, per file/hunk where relevant, (a) every place the diff violates a documented standard, the repo's or a personal one: cite the standard (file + the rule). In a personal standards file, apply the sections for every repo and the ones for this repo only, and where it disagrees with a documented repo standard, follow the repo; and (b) any baseline smell you spot: name it and quote the hunk. Documented-standard breaches can be hard; baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

## Output

Findings in the rubric's finding format, or one clean line.
