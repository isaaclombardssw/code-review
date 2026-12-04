# Spec

Does the change do what was asked, and does the PR say what the change does?

## Runs

Always, unless there's no spec and no PR body (see the orchestrator's step 2).

## Model

`sonnet`

## Hand it

- The diff command and commit list.
- The spec: its path, or the fetched issue body and comments.
- The PR body, if a PR exists.
- The personal standards file about pull requests, if there is one: the folder `$CODE_REVIEW_STANDARDS`, or `~/.claude/standards`, and the file its `README.md` names for PRs and descriptions.

## Brief

"You are the Spec reviewer. Check the diff against the spec and the PR body. Report:

(a) requirements the spec asked for that are missing or partial;
(b) behaviour in the diff that wasn't asked for (scope creep);
(c) requirements that look implemented but where the implementation looks wrong;
(d) PR body claims the diff contradicts, and anything the diff does that the body doesn't mention. A change hiding behind a narrow headline is a finding in its own right;
(e) the PR naming a closed or wrong issue, and anything the PR body is missing that the pull-request standards you were handed ask for (apply the sections for every repo and for this repo only): each of those is a **minor**;
(f) if the spec has an `Affected consumers` list: a consumer marked `update` that the diff leaves untouched, and any shared symbol, shape or default the diff changes whose consumers are not on the list (search for its references).

Quote the spec or body line for each finding. Under 400 words."

## Output

Findings in the rubric's finding format, or one clean line.
