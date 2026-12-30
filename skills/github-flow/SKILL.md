---
name: github-flow
description: Runs a repository with GitHub Issues, Projects and Milestones through gh. Use when the user says "setup", "plan", "capture", "start N", "ship" or "release vX.Y.Z", or asks to plan a version, a milestone or a roadmap, note an idea in the backlog, start work on an issue, open the PR for the current work, or publish a version. Also use before any feature, change or fix, even a small one, in a repository whose CLAUDE.md has a "GitHub flow" section.
---

# github-flow

One repository = one GitHub Project, copied from the user's "Dev Template". Issues are the backlog. One milestone = one version with one theme, titled `vX.Y.Z — Theme` (`vX.Y.Z` is the tag name). One branch and one PR per issue, one issue at a time.

## Rules

- Everything goes through `gh`. If a command fails, show the error and stop. No workarounds.
- Before any command except `setup`, read the "GitHub flow" section of the repository's `CLAUDE.md`: Project, Tests, Version. If it is missing, offer `setup` and stop.
- Statuses: `Backlog → Ready → Spec → Dev → Review → Done`.
  - GitHub sets `Backlog` (issue added), `Review` (PR linked) and `Done` (issue closed) on its own.
  - You set `Spec` and `Dev`, and `Ready` for the issues of an approved `plan`.
- Every change is an issue, and every issue that ships has a milestone. A request that fits in one PR: `capture`, then `start`. More than one PR: `plan`. In the backlog, an issue has no milestone yet; it gets one at `start` at the latest.
- What goes into a version is the user's decision: `plan` proposes, the user approves. An idea that comes up while a version is in progress goes to the backlog, without a milestone.
- To set a field: `~/.claude/skills/github-flow/set-field.sh "<Project>" <issue-url> <Field> <Value>`.
- Never delete a label, an issue, a milestone or a project.
- **Always** end your reply with this block:

  ```
  ### Manual steps
  - …            (or "None.")
  ```

## Version format

The milestone description, the CHANGELOG entry and the GitHub release all use these sections, in this order. Leave out the empty ones. One short line per issue, written for the person who uses the product.

```markdown
# v1.3.0 — Search Experience

## ✨ Features
- New search experience
- Advanced filtering

## 🎨 Improvements
- Redesigned navigation
- Improved responsive layout

## 🐛 Bug fixes
- Fixed date filtering
- Fixed image loading
```

The `#` line is the title of the milestone and of the release: do not repeat it in their text. The label of the issue gives the section:

| Label | Section |
|---|---|
| `enhancement`: something new | ✨ Features |
| `improvement`: something that exists gets better | 🎨 Improvements |
| `bug` | 🐛 Bug fixes |
| `chore`, `documentation` | 🔧 Maintenance |

## setup

Run at the repository root, on a branch `github-flow-setup` created from the up-to-date default branch.

1. `gh auth status` must show the `project` scope. Otherwise stop and give `gh auth refresh -s project`.
2. Get `OWNER` and `REPO` with `gh repo view --json owner,name --jq '.owner.login+" "+.name'`, and `ME` with `gh api user --jq .login`.
3. **Labels**:
   - `gh label create chore --color c5def5 --description "Maintenance, tooling" --force`;
   - `gh label create improvement --color fbca04 --description "Something that exists gets better" --force`;
   - propose 2 or 3 area labels taken from the repository structure, have them approved, then run `gh label create <area> --color ededed --force` for each;
   - keep the existing labels.
4. **Project**:
   - look for it: `gh project list --owner $OWNER --format json --jq ".projects[]|select(.title==\"$REPO\")|.number"`;
   - if it does not exist:
     - `TEMPLATE=$(gh project list --owner $ME --format json --jq '.projects[]|select(.title=="Dev Template")|.number')`;
     - if `TEMPLATE` is empty, stop: the README explains how to copy the template;
     - otherwise `gh project copy $TEMPLATE --source-owner $ME --target-owner $OWNER --title "$REPO"`;
   - then `gh project link <n> --owner $OWNER --repo $OWNER/$REPO`;
   - add the open issues that already exist, which auto-add does not pick up: `gh issue list --state open --limit 500 --json url --jq '.[].url' | while read u; do gh project item-add <n> --owner $OWNER --url "$u" >/dev/null; done`.
5. **Repository**: `gh repo edit --delete-branch-on-merge`.
6. **Templates**: copy the skill's templates into the repository, without overwriting the files that already exist:
   - `mkdir -p .github/ISSUE_TEMPLATE && cp -n ~/.claude/skills/github-flow/templates/ISSUE_TEMPLATE/* .github/ISSUE_TEMPLATE/`;
   - `cp -n ~/.claude/skills/github-flow/templates/pull_request_template.md .github/`, unless the repository already has a PR template.
7. **`.gitignore`**: add the line `docs/superpowers/` if it is missing.
8. **CI**: if the repository has a test command, run it locally first. If it passes, create `.github/workflows/test.yml` from this model, adapted to the stack (for example, add the browser install if the tests need it):

   ```yaml
   name: test
   on:
     pull_request:
     push:
       branches: [main]
   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 22
             cache: npm
         - run: npm ci
         - run: npm test
   ```

   If there are no tests, there is no CI: note `Tests: none`.
9. **`CLAUDE.md`**: add this section (create the file if it is missing):

   ```markdown
   ## GitHub flow
   - Project: <REPO>
   - Tests: <command, or "none">
   - Version: <files where the version changes at release, or "none">

   Tracking goes through the github-flow skill: plan, capture, start #N, ship, release vX.Y.Z.
   Every change is an issue in a milestone, before brainstorming or code: one PR → `capture` then `start`, more than one → `plan`.
   ```

10. Commit `Set up github-flow`, push, then `gh pr create --title "Set up github-flow" --body "Labels, project, templates, CI and the GitHub flow section of CLAUDE.md."`.

Manual steps:
- Turn on auto-add: https://github.com/users/<OWNER>/projects/<n>/workflows (for an organization, `orgs/<OWNER>`) → **Auto-add to project** → **Edit** → repository `<REPO>`, filter `is:issue is:open` → **Save and turn on workflow**.
- Review and merge the setup PR (give its link).

## plan <request>

For a request that needs more than one PR, before brainstorming or code. For a single idea, use `capture`.

1. Read what exists, to reuse it instead of duplicating it:
   - the last version: `gh release list --limit 1`;
   - the open milestones: `gh api "repos/{owner}/{repo}/milestones?state=open" --jq '.[]|"\(.number) \(.title) (\(.open_issues) open)"'`;
   - the open issues: `gh issue list --state open --limit 200 --json number,title,labels,milestone`.
2. Split the request into issues. One issue = one PR = one result that can be tested and merged alone. Split by result ("Filter by date"), not by layer ("Backend", "Frontend").
3. Group the issues into milestones. One milestone = one theme, 2 to 7 issues, useful if released alone. If there are more issues or several themes, make several milestones, the most useful first. If an open milestone already has the theme, add to it.
4. Number each new milestone from the last version, open milestones included: breaking change → major, at least one feature → minor, otherwise patch. With no version yet, start at `v0.1.0`.
5. Show each milestone in the version format, then its issues in working order (what the others depend on comes first) with their label, and what you leave out. **Wait for the user's approval: create nothing on GitHub before it.**
6. Once approved, for each milestone, lowest version first:
   - write the sections to a temporary file, then `gh api repos/{owner}/{repo}/milestones -f title="vX.Y.Z — Theme" -F description=@<file>`. For an existing milestone, add the new lines to its description with `gh api -X PATCH repos/{owner}/{repo}/milestones/<number> -F description=@<file>`;
   - if the `improvement` label is missing, create it with the command from `setup`;
   - create the issues in working order: `gh issue create --title "<title>" --body-file <file> --label <label> --milestone "vX.Y.Z — Theme" --project "<Project>"`. For an issue that already exists: `gh issue edit N --milestone "vX.Y.Z — Theme"`. Body:

     ```markdown
     ## What
     <the result, in one or two sentences>

     ## Why
     <the problem it solves>

     ## Done when
     - [ ] <2 to 4 points that can be checked>
     ```
7. When all the issues exist, `set-field.sh "<Project>" <url> Status Ready` for each one. GitHub sets `Backlog` a few seconds after an issue is added: after 10 seconds, check with `gh project item-list` and set again the ones that moved back.

Then give the milestone links and offer to `start` the first issue.

Manual steps: none.

## capture <idea>

1. Pick the label: `enhancement` (idea), `improvement`, `bug`, `chore` or `documentation`, plus an area when it is obvious.
2. Write a short title and a body that keeps the user's words. No spec: it is an idea.
3. `gh issue create --title "<title>" --body "<body>" --label <label> --project "<Project>"`.
4. If the user gives a priority: `set-field.sh "<Project>" <url> Priority P1|P2|P3`.

Manual steps: prioritise, move to `Ready` and set a milestone whenever you want. Give the issue link.

## start #N

Without a number, take the lowest-numbered `Ready` issue of the lowest open version (`<n>` is the project number, found as in `setup`): `gh project item-list <n> --owner <OWNER> --limit 500 --format json --jq '.items[]|select(.status=="Ready" and .milestone)|"\(.milestone.title) #\(.content.number) \(.title)"'`.

1. `gh issue view N --json title,body,labels,milestone,state,url`.
   - Closed issue: stop.
   - No milestone: propose one, and set it once the user agrees (commands in `plan`, step 6).
     - A milestone is in progress (it has closed issues): that one. Its work is already on the default branch, so the change ships with it.
     - Otherwise, a new one, even for a single issue: for a fix, the next patch of the last release (`v1.3.1 — Date filter fix`); for the rest, numbered as in `plan`.
2. `git status --porcelain` must be empty. Otherwise stop and ask what to do with the changes in progress. Then `git switch <default branch> && git pull --prune`.
3. `set-field.sh "<Project>" <url> Status Spec`.
4. `gh issue develop N --name N-<3-4 words of the title in kebab-case> --checkout`. This links the branch to the issue.
5. Invoke `superpowers:brainstorming` with the issue (title and body) as the brief.
   - The spec and the plan go in `docs/superpowers/`, which git ignores: **do not commit them**. This rule overrides the brainstorming skill's commit step.
   - Without the superpowers plugin, agree on the approach with the user and write a short spec and plan in `docs/superpowers/` yourself.
   - If the work needs several PRs, create one sub-issue per PR: `gh issue create --title "…" --body "Part of #N" --label <label> --project "<Project>"`, then `gh api repos/{owner}/{repo}/issues/N/sub_issues -F sub_issue_id=$(gh api repos/{owner}/{repo}/issues/<M> --jq .id)`. Then continue with `start #<first sub-issue>`.
6. Once the plan is approved, before the first line of code: `set-field.sh "<Project>" <url> Status Dev`.

Manual steps: approve the spec, then the plan, when they are presented.

## ship

1. The issue number is the branch prefix (`N-…`). Otherwise ask for it.
2. Run the test command from `CLAUDE.md`. If it fails, stop. Then check each **Done when** point of the issue, if it has any: if one is not met, say which one and stop.
3. `git push -u origin HEAD`.
4. Write the PR body from the template:
   - `Closes #N`;
   - **Decisions**: 3 to 6 points from the local spec (`docs/superpowers/specs/`): what is done, what is left out and why;
   - **Tests**: the command run and its result.
5. `gh pr create --title "<issue title>" --body-file <temporary file>`, with `--milestone "<issue milestone>"` when it has one.
6. After 10 seconds, check that the issue is in `Review` (`gh project item-list`). Otherwise set it with `set-field.sh`.

Manual steps: review and merge the PR (give its link). The issue will move to `Done` on its own. Then give what comes next in the milestone: `start #M`, or `release vX.Y.Z` if this was its last open issue.

## release vX.Y.Z

If the tag already exists (`gh release view vX.Y.Z`), stop: the version is published.
If a merged PR is called "Release vX.Y.Z" (`gh pr list --state merged --limit 100 --json number,title --jq '.[]|select(.title=="Release vX.Y.Z")|.number'`), go to phase 2. Otherwise start with phase 1. Do not use `--search` here: the search index lags a few seconds behind a merge.

Both phases need the number and the full title of the milestone: `gh api "repos/{owner}/{repo}/milestones?state=open" --jq '.[]|select(.title|split(" ")[0]=="vX.Y.Z")|"\(.number) \(.open_issues) \(.title)"'`. No milestone: stop.

**Phase 1: prepare**

1. If issues are still open, list them (`gh issue list --milestone <number> --state open`) and stop.
2. `gh issue list --milestone <number> --state closed --limit 200 --json number,title,labels,stateReason`. Leave out the issues closed as `NOT_PLANNED`.
3. Look for forgotten PRs: list the ones merged since the last version, and set aside those that close an issue of step 2.

   ```bash
   SINCE=$(gh release list --exclude-drafts --limit 1 --json publishedAt --jq '.[0].publishedAt // ""') \
   gh pr list --state merged --base <default branch> --limit 200 --json number,title,mergedAt,milestone,closingIssuesReferences \
     --jq '.[]|select(.mergedAt>env.SINCE)|"#\(.number) \(.title) | closes \([.closingIssuesReferences[].number]) | \(.milestone.title // "no milestone")"'
   ```

   - Already in this milestone: it counts as an issue of the version.
   - Any other: show the list and wait for the user to say which ones go into the version. For each yes: `gh pr edit <number> --milestone "<milestone title>"`, and it counts as an issue of the version.
4. Create the branch `release-vX.Y.Z` from the up-to-date default branch.
5. Set `X.Y.Z` in every file listed on the "Version" line of `CLAUDE.md`.
6. At the top of `CHANGELOG.md` (create it if it is missing), write the version entry: a `##` heading in the style of the previous entries (`## X.Y.Z · YYYY-MM-DD · Theme` for the first one), then the sections of the version format as `###`. One line per issue of steps 2 and 3, followed by `(#N)`. Start from these issues, not from the milestone description: the plan may have changed.
7. Run the tests, commit `Release vX.Y.Z`, push, then `gh pr create --title "Release vX.Y.Z" --body "<the CHANGELOG entry>" --milestone "<milestone title>"`.

Manual steps: merge the release PR, then run `release vX.Y.Z` again.

**Phase 2: publish**

1. `git switch <default branch> && git pull`.
2. `gh release create vX.Y.Z --target <default branch> --title "<milestone title>" --notes "<the sections of the CHANGELOG entry, as ##>"`. This also creates the tag.
3. `gh api -X PATCH repos/{owner}/{repo}/milestones/<number> -f state=closed`.

Manual steps: none.
