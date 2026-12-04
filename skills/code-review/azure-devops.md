# Azure DevOps

The review itself is the same on Azure DevOps: it reads the checked-out code and `git diff`. Only the steps that talk to the host differ. Read this file when the PR URL, or the repo's `origin` remote, contains `dev.azure.com` or `visualstudio.com`. Everything not listed here runs exactly as in [SKILL.md](SKILL.md).

## What changes

| Step | GitHub | Azure DevOps |
|---|---|---|
| Pin the fixed point from a PR | `gh pr view` | The PR's JSON from the REST API, below |
| Read the PR body | `gh pr view --json body` | `.description` in the same JSON |
| Find the spec | `gh issue view` | The PR's linked work items, below. `#123` or `AB#123` in a commit means a work item |
| Check out the PR | `gh pr checkout`, or a worktree | `git fetch` then `git checkout` or `git worktree add`, below |
| Post the review | `gh api .../reviews` | **Passed on.** Never post. Print each comment for the user to paste |

Passed on entirely, because they exist only on GitHub: posting inline comments and suggestions, and the changeset skip label. Say in the Coverage line that the review ran on Azure DevOps and which of these were skipped.

## Sign in

There is no `gh`. Get a short-lived token from the Azure CLI. The resource id is the same for every Azure DevOps organisation:

```bash
TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv 2>/dev/null)
```

- If a call comes back 401 or 403, the account may be a guest in that organisation: get the token again with `--tenant <tenant id>` (`az account list` shows them).
- Keep the token in a shell variable only. Never write it to a file, print it, or pass it to a sub-agent. It lasts about an hour; on a later 401, run the line again.
- Use `dev.azure.com` URLs. A `visualstudio.com` URL drops the header on redirect.
- If `az` is missing or not signed in, don't stop the review. Ask the user for the target branch and, if they have it, the PR description and work item text. Then carry on from the fixed point as usual.

## Read the PR

From the URL `https://dev.azure.com/<org>/<project>/_git/<repo>/pullrequest/<N>`, with `BASE="https://dev.azure.com/<org>/<project>/_apis/git/repositories/<repo>"`:

```bash
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/pullRequests/<N>?api-version=7.1"
```

- Fixed point: `origin/<targetRefName without refs/heads/>`.
- The PR's head: `lastMergeSourceCommit.commitId`. `HEAD` must equal it, by the same rule as on GitHub.
- Body: `.description`. Title: `.title`. If `.isDraft` is true, say so in the report.

To fetch and check out, in place or in a worktree by the rule in SKILL.md's step 1, and never over uncommitted work:

```bash
git -c http.extraHeader="Authorization: Bearer $TOKEN" fetch origin <source branch> <target branch>
git checkout <source branch>                                  # in place
git worktree add --detach <path> origin/<source branch>       # in a worktree
```

## Find the spec

```bash
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/pullRequests/<N>/workitems?api-version=7.1"
curl -s -H "Authorization: Bearer $TOKEN" "https://dev.azure.com/<org>/<project>/_apis/wit/workitems/<id>?\$expand=fields&api-version=7.1"
```

The spec is the work item's `System.Title`, `System.Description` and `Microsoft.VSTS.Common.AcceptanceCriteria`. Paste the text into Spec's prompt: sub-agents don't get the token. No linked work item is the same as no issue on GitHub (step 2's rule 4).

## Posting

Don't. When the user asks to post, print each finding they picked in the "Writing a posted comment" shape, under its `file:line`, in one block they can copy from. A fix that is a concrete line change goes in a plain code block, since the `suggestion` block is GitHub's.

## The ledger

Record `repo` as `<project>/<repo>` and `pr` as the PR number.
