---
name: review-pr
description: Review someone else's pull request when the user may not know its context. Claude builds a brief from the pull request, its tickets and the repo's own rules, applies any saved review standards that fit, reviews, then posts or brings the findings back depending on the mode. Invoke for "review this PR <link>", for /review-pr, and for "they pushed changes, take another look" on a pull request already reviewed.
---

# Reviewing a pull request

The user often doesn't know the context of the pull requests they're asked to review, so they can't say what to look for. Build that context yourself, review against it, and report so they can act without opening the pull request. The user's approval means a review ran and found nothing blocking, not that they read the change.

Start right away. Don't stop to confirm the brief.

## Mode

`/review-pr <link> [draft|post]`, or the same in words.

- **draft**, the default: post nothing. Report the findings and the exact review you would post, and post it once the user approves that draft.
- **post**: post the review yourself when nothing needs the user. Stop and report instead when a finding is Blocking, or turns on intent or product behavior the code can't settle.

"Don't post" or "run the findings past me" means draft. "Post if nothing major" or "go ahead and post" means post. When it's unclear, draft.

Never request changes without the user's go-ahead.

## 1. Build the brief

Gather:

- `gh pr view <n> -R <owner/repo> --json title,body,author,baseRefName,headRefName,headRefOid,isDraft,files,reviews,url` and `gh pr diff <n> -R <owner/repo>`.
- The ticket keys in the title, else in the branch name. Read each ticket and its parent epic.
- Pull requests the description links, earlier ones for the same ticket (`gh pr list -R <owner/repo> --state all --search <KEY>`), and any counterpart in another repo.
- The repo's own agent rules for the changed code: the root `CLAUDE.md` and `AGENTS.md`, `CLAUDE.md` files in the changed projects' folders, and `.claude/rules/*.md` files whose `paths:` globs match a changed file. These are the team's written standards.
- Existing reviews and threads, bots' included (see Commands). A bot's comment is a lead to verify, not a finding.
- The plan note for the ticket or its epic, if plan notes are on and one exists.
- If the purpose is still unclear, `unblocked-context-research`, when available.

If the working directory is a checkout at `headRefOid`, read surrounding code there, and build or run the tests a finding depends on. Otherwise read files with `gh api repos/<owner/repo>/contents/<path>?ref=<headRefOid>`. Never check out the branch or change the working tree.

Write the brief in a few lines each:

- **Why it exists:** the problem, from the ticket and description.
- **What it changes.**
- **Where the risk is:** what could break, and for whom.
- **Check in particular:** what you'll verify, including what applied standards and repo rules require.

## 2. Apply saved standards

Saved standards live in `${XDG_STATE_HOME:-$HOME/.local/state}/review-pr/standards/`: one markdown file per series of related pull requests, plus one per repo for repo-wide rules. They hold work details, so they stay there and never in this skill.

```markdown
# Orders API v2

**Repo:** acme/shop
**Applies to:** pull requests that add to or change the v2 orders endpoints.
**Ends when:** src/Orders.V1/ is gone from the default branch.
**Why it ends there:** these compare v2 against the v1 code in that folder.

- v2 should return everything v1 returns for the same request.
- Each v2 endpoint's permissions should match its v1 counterpart.
```

For each file whose Repo matches:

1. Decide from its Applies to line, the brief and the diff whether it applies. "Every pull request" always does. When it's borderline, apply it and say so in the verdict line; an extra check costs less than a missed one.
2. If it applies, check its Ends when against the default branch: a path with `gh api repos/<owner/repo>/contents/<path>`, a ticket's status in Jira. If it has ended, skip the file.
3. Record one verdict line: `<file>: applied (<why>)`, `skipped (<why>)`, or `ended (<what you checked>)`.

Every report lists every verdict line, so a miss is visible.

## 3. Review

Read the whole diff. Work through the brief's Check in particular list first, then everything else.

A finding says what breaks, for whom, and how you know: the code path you traced, the test you ran, the v1 line it differs from. Verify bot leads the same way. A finding you can't support is a question for the user, not a comment.

Label each finding:

- **Blocking:** must change before merge. Wrong behavior, lost or exposed data, or a broken applied standard or repo rule.
- **Non-blocking:** worth fixing, but fine to merge without.
- **Optional nit:** wording, naming, style.

## 4. Draft the review

Put comments on lines, not all in the review body. Each opens with its label in bold. GitHub accepts line comments only inside the diff's hunks; a finding elsewhere goes in the body with its file and line. Use a `suggestion` block for a small, concrete fix.

Keep the body to a sentence or two. With several labeled comments, say what the labels mean. If the author might assume you checked something you didn't, say so.

Event: `APPROVE` when nothing is Blocking. `REQUEST_CHANGES` only with the user's go-ahead.

Everything posted is written as the user. Follow CLAUDE.md's rules for writing as them, except that in post mode the request itself approves the review's text in advance.

## 5. Post or stop

Before posting, check `headRefOid` again. If it moved, review the new commits as in Second pass first.

Build the payload in Python so quoting can't break it, post it, then list the new review's comments and confirm each landed on its intended line (see Commands). Don't wait for CI.

## 6. Report

Follow CLAUDE.md's rules for writing to the user, in this order:

1. What happened: posted (with the link and event), or waiting on them and why.
2. What needs them. Lay out each decision as CLAUDE.md describes.
3. The brief.
4. The standards verdict lines.
5. Findings, most severe first: label, `file:line`, what breaks, how you know, and the comment text.
6. What you didn't check.
7. Standards to save, change or delete.

## Second pass

Use this when the author pushes changes, or when `/review-pr` names a pull request the user already reviewed (a review authored by `gh api user -q .login`).

1. Find the user's latest review and its `commit_id`.
2. List the pull request's commits after that one. Skip merge commits, since their changes are other branches' work; in a local checkout, `git show --cc <merge>` shows any conflicts the author resolved by hand. If the reviewed commit is gone after a force push, review the whole diff again.
3. Check everything those commits touch against the same brief and standards, including whether they broke something that was fine before.
4. For each of the user's open threads: if the code or the author's reply settles it, resolve it in post mode or propose resolving it in draft. If it's unaddressed, say so. If the author disagrees, bring it to the user.
5. Post or stop by the same rules. A push can dismiss an earlier approval, so approve again when nothing is Blocking.

## Saving standards

When the user's request gives guidance that would hold for later pull requests in the same series or repo, propose a standards file in the report, or an edit to an existing one. Guidance about this pull request alone ("it deploys dark, so be lenient") stays in its brief.

Work out Ends when from what the standards depend on:

- **Something that will go away:** when it's gone. Tie it to that fact in the code, not to the ticket expected to remove it; tickets close before or after the code changes.
- **Nothing that goes away:** `none`.
- **A plan or schedule the code doesn't show:** propose a guess, and say it's a guess.

Write or change a file only after the user says yes. When a file has ended, ask whether to delete it, and delete it only on yes.

Don't create plan notes for a review of someone else's work.

## Commands

Review threads, with their ids for resolving:

```sh
gh api graphql -F owner=<owner> -F repo=<repo> -F n=<number> -f query='
query($owner:String!,$repo:String!,$n:Int!){ repository(owner:$owner,name:$repo){ pullRequest(number:$n){
  reviewThreads(first:100){ nodes{ id isResolved isOutdated path line originalLine
    comments(first:20){ nodes{ author{login} createdAt body } } } } } } }'
```

Resolve a thread:

```sh
gh api graphql -f id=<thread id> -f query='mutation($id:ID!){ resolveReviewThread(input:{threadId:$id}){ thread{ isResolved path } } }'
```

The user's latest review, and the commits on the pull request (2 parents means a merge):

```sh
gh api repos/<owner/repo>/pulls/<n>/reviews --paginate -q "[.[] | select(.user.login==\"$(gh api user -q .login)\")] | last | \"\(.state) \(.commit_id)\""
gh api repos/<owner/repo>/pulls/<n>/commits --paginate -q '.[] | "\(.sha) parents=\(.parents|length) \(.commit.message|split("\n")[0])"'
gh api repos/<owner/repo>/commits/<sha>    # one commit's files and patches
```

Post a review. For a comment on a range, add `"start_line"` and `"start_side": "RIGHT"`.

```sh
PAYLOAD=<scratchpad>/review.json
python3 -I - "$PAYLOAD" <<'EOF'
import json, sys
json.dump({
    "commit_id": "<headRefOid>",
    "event": "APPROVE",
    "body": "<a sentence or two>",
    "comments": [{"path": "<path>", "line": 42, "side": "RIGHT", "body": "**Optional nit:** <text>"}],
}, open(sys.argv[1], "w"), ensure_ascii=False)
EOF
gh api repos/<owner/repo>/pulls/<n>/reviews --method POST --input "$PAYLOAD" -q '.id, .state, .html_url'
gh api repos/<owner/repo>/pulls/<n>/reviews/<review id>/comments -q '.[] | "\(.path):\(.line) \(.body[0:40])"'
```
