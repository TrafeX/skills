# Handoff to an Orca workspace

In the Orca app, this session either keeps the change or hands it off to a new Orca workspace with its own agent session; section 1 decides. After a handoff, that session does all of the work, from cleaning up to the PR.

`<orca>` is the value of `ORCA_CLI_COMMAND`. When only `ORCA_TERMINAL_HANDLE` is set, it is `orca-dev` if `ORCA_DEV_REPO_ROOT` is set too, otherwise `orca`. `<remote>`, `<base>` and the current worktree are as in [SKILL.md](SKILL.md) step 1.

## 1. Decide

When this session already handed this change off, point the developer to that workspace instead of handing off again. When they explicitly want the work here, first have them confirm that the other session has stopped. Then go on in that workspace's worktree, on its branch, from the step it had reached, instead of opening a fresh one.

Stay in this session, and go on with the skill as usual, when one of these holds:

- the developer asked to work in this session;
- the request says it was handed off from another Orca session;
- the current worktree meets the reuse conditions of [SKILL.md](SKILL.md) step 2. Run `git fetch <remote>` before checking them.

Otherwise, hand off.

When the settings file is missing, take `<remote>` and `<base>` from `git remote -v` and the remote's default branch, without asking; the new session proposes the settings.

## 2. Hand off

1. Pick a branch name from the request, as in the conventions the settings name (without settings, as the existing branches are named). Take one that no local branch, no branch on `<remote>` and no merged PR has: Orca adds a number to a taken name, and the new session does not reuse a worktree whose branch name has a merged PR.
2. Write the prompt to a new file outside the repo (the session's scratchpad) with the Write tool, so the shell never parses the request's text:

   ```markdown
   /trafex:implement <the developer's request, word for word>

   Handed off from another Orca session: do the work in this session. If `/trafex:implement` is not available here, read <absolute path of this skill's SKILL.md> and follow it.

   <what the conversation already settled: the issue, decisions, and absolute paths of files and screenshots>
   ```

   The new session sees nothing else of this conversation, and starts in another checkout.
3. From the current worktree, run:

   ```bash
   <orca> worktree create --name <slug> --branch <branch> --base-branch <remote>/<base> --no-parent --agent claude --activate --prompt "$(cat <prompt-file>)" --json
   ```

   `--agent` is the agent this session runs on: `claude` for Claude Code, otherwise its id from `<orca> agent installed --json`.

The handoff succeeded when the reply names the new worktree and `result.launch.prompt.outcome` is `journaled` or `handed-to-terminal`. Tell the developer the workspace's name and branch and that the work continues there, then stop: this session's part of the change is done.

## 3. When the handoff fails

Report the error. Two sessions must never work on the same change, so first settle whether one was started:

1. When the command could not start or connect (no CLI, Orca not running), nothing was sent: there is no workspace.
2. When the reply was lost (a timeout or dropped connection) and the error gives an `operationId`, run the exact same command once more with `--retry-launch <operationId>` added. That replays the launch; a second `worktree create` without it could start a second session. Judge its reply as in section 2.
3. Otherwise, or when the replay does not settle it, look for `<branch>` with `git worktree list` and `git branch --list <branch>`. When Orca refused the command and neither shows it, there is no workspace. After a lost reply the create may still be running, so a missing branch proves nothing: look again after a minute, and when it is still missing the outcome is unclear.
4. When the workspace exists, look for an agent in it by the path `git worktree list` gives, since a branch name can match another repo's workspace: `<orca> agent list --worktree path:<path> --json` and `<orca> terminal list --worktree path:<path> --json`; a terminal agent that just started may show only in the second.

Then:

- **No workspace, or a workspace without an agent:** go on with the skill in this session, with a fresh worktree in [SKILL.md](SKILL.md) step 2. Name a leftover workspace to the developer, leave it in place, and pick another branch name, since it holds `<branch>`.
- **An agent runs there:** the change is that session's. Tell the developer where it is, and, when the prompt was not confirmed as delivered, give them the prompt's text to paste if it is missing there. Then stop.
- **Still unclear:** the workspace exists but Orca does not show whether an agent runs in it, or a lost create may still be running. Ask the developer whether a session runs there before doing anything else.
