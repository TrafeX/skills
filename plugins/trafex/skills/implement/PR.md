# Pull request

This step works on GitHub (`gh`) and on GitLab (`glab`). The forge follows from the host in the URL of `<remote>` (`git remote get-url <remote>`): `github.com` is GitHub, a host containing `gitlab` is GitLab. For a self-hosted forge whose host says neither, ask the developer which forge it is; then open the PR with `gh` or `glab` accordingly and pass `--forge github|gitlab` to `watch-ci`. "PR" means a merge request on GitLab. The large route ([LARGE.md](LARGE.md)) stays GitHub-only.

Every PR body is written by following `<upstream>/pr/SKILL.md` (Summary, Evidence, Merge Danger), using the glossary's terms, followed by a line naming the issues it closes:

```markdown
<body from the pr skill>

Closes #<issue>
```

Leave out the `Closes` line when there is no issue; GitLab reads the same syntax. The PR title follows the commit subject rule in the conventions the settings name.

## Look at the change first

Before the title and body, ask the developer whether they want to look at the change first, or open the PR now. Do not name a phone or a preview in that question. When they want to look at it, ask a second question: locally, in their own checkout where their dev server runs, or via Tailscale, for example on their phone?

### Via Tailscale

Read `../preview/SKILL.md`, relative to this skill's base directory, and follow it to start a preview of `<branch>`'s worktree. Fixes they ask for go on `<branch>` in that worktree, each as its own commit, followed by the settings' full checks; on the large route, push them (`git push <remote> <branch>`). Once they are done looking, stop the preview with `stop --purge` and continue below.

### Locally

1. Git refuses to check out a branch that another worktree holds, so free it when `git -C <worktree> status --porcelain` is empty: when `<worktree>` is the current worktree ([SKILL.md](SKILL.md) step 1), `git -C <worktree> switch --detach`, since the session runs in it; otherwise `git worktree remove <worktree>`, run from `<root>`, not from inside the worktree. The commits stay on the branch. With uncommitted changes, stop and ask: they belong in a commit first.
2. Switch their checkout yourself: when `git -C <root> status --porcelain` is empty, note the branch it is on (`git -C <root> branch --show-current`), run `git -C <root> switch <branch>`, and run the settings' install command in `<root>` when the change touches dependencies. With uncommitted changes in their checkout, stop and ask: they are the developer's own work. Tell them the branch is checked out, and which branch they were on, so they can switch back.
3. Wait until they report back. Fixes they ask for go on `<branch>` in their checkout, each as its own commit, followed by the settings' full checks; this is the only time the flow works outside a worktree. On the large route, push them (`git push <remote> <branch>`), since the draft PR already tracks the branch.
4. Then continue below. Push and PR commands work from `<root>`, since the branch is a ref the checkouts share. When step 1 detached the current worktree, attach it again with `git -C <worktree> switch <branch>` once their checkout no longer holds `<branch>`; until then, later fixes go in their checkout, as in step 3.

## Open the PR

When the developer chose to open the PR, or asks for one, that is the approval: open it straight away, without first showing the title and body.

- Small route: `git push -u <remote> <branch>`, then
  - GitHub: `gh pr create --base <base> --head <branch> --title "<title>" --body-file <file>`;
  - GitLab: `glab mr create --source-branch <branch> --target-branch <base> --title "<title>" --description-file <file> --yes`.
- Large route: update the draft PR and mark it ready, as in [LARGE.md](LARGE.md) step 8.

Report the PR's URL; they read the title and body there.

## Watch CI

Right after opening the PR, or marking it ready, start `<scripts>/watch-ci <n> --remote <remote>`. `<n>` is the PR's number. `<scripts>` is `../../scripts`, relative to this skill's base directory; call the script by its absolute path, from the worktree or checkout that has `<remote>`. Run it as a background command that notifies you when it exits, with a timeout of two hours. Do not poll it yourself and do not wait for it: hand back to the developer while it runs.

When it exits, tell the developer straight away what it printed:

- `GREEN` (exit 0): all checks passed; say so in one line with the PR's URL.
- `FAILED` (exit 1): name each failing check with its link and read its log: on GitHub `gh run view <run-id> --log-failed` (the run id is in the link, `.../actions/runs/<run-id>/...`), on GitLab `glab ci trace <job-id>` (the job id ends the link, `.../-/jobs/<job-id>`). Give the cause in a sentence or two and offer to fix it. A fix goes on `<branch>` as its own commit, followed by the settings' full checks and a push; then start `watch-ci` again.
- `NO CHECKS` (exit 2): say the PR has no CI checks.
- `ERROR` (exit 3): `gh` or `glab` kept failing, so the CI could not be read. Quote the error it printed, for example an expired login, and say what would fix it; once it is fixed, start `watch-ci` again.
- `WAITING` (exit 4): CI did not finish within 90 minutes, or a GitLab pipeline waits on a manual job. Name what it waits on, with links. For a manual job, say that someone has to start it; otherwise offer to start `watch-ci` again.

The same holds after every later push to the PR: start a new `watch-ci` once the push is done, after stopping one that still runs.
