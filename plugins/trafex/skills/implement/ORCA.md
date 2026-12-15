# Handoff to an Orca workspace

In the Orca app, each change gets its own Orca workspace with its own agent session. That session does all of the work, from cleaning up and proposing missing settings to the grilling and the PR; this one only hands off.

`<orca>` is the value of `ORCA_CLI_COMMAND`. When only `ORCA_TERMINAL_HANDLE` is set, it is `orca-dev` if `ORCA_DEV_REPO_ROOT` is set too, otherwise `orca`. `<remote>`, `<base>` and the current worktree are as in [SKILL.md](SKILL.md) step 1.

## 1. Decide

Stay in this session, and go on with the skill as usual, when one of these holds:

- the developer asked to work in this session;
- the request says it was handed off from another Orca session;
- the current worktree meets the reuse conditions of [SKILL.md](SKILL.md) step 2. Run `git fetch <remote>` before checking them.

Otherwise, hand off.

When the settings file is missing, take `<remote>` and `<base>` for this check from `git remote -v` and the remote's default branch, without asking; the new session proposes the settings.

## 2. Hand off

1. Pick a branch name from the request, as in the conventions the settings name (without settings, as the existing branches are named). Take one that no local branch, no branch on `<remote>` and no merged PR has: Orca adds a number to a taken name, and the new session does not reuse a worktree whose branch name has a merged PR.
2. Write the prompt to a new file outside the repo (the session's scratchpad) with the Write tool, so the shell never parses the request's text:

   ```markdown
   /trafex:implement <the developer's request, word for word>

   Handed off from another Orca session: do the work in this session.

   <what the conversation already settled: the issue, decisions, and absolute paths of files and screenshots>
   ```

   The new session sees nothing else of this conversation, and starts in another checkout.
3. From the current worktree, run:

   ```bash
   <orca> worktree create --name <slug> --branch <branch> --base-branch <remote>/<base> --no-parent --agent claude --activate --prompt "$(cat <prompt-file>)" --json
   ```

   `--agent` is the agent this session runs on: `claude` for Claude Code, otherwise its id from `<orca> agent installed --json`. Without settings, leave out `--base-branch`; Orca then uses the repo's default base.

The handoff succeeded when the reply names the new worktree and `result.launch.prompt.outcome` is `journaled` or `handed-to-terminal`. Tell the developer the workspace's name and branch and that the work continues there, then stop: this session's part of the change is done.

## 3. When the handoff fails

Report the error. Two sessions must never work on the same change, so first settle whether one was started:

1. When the reply was lost and the error gives an `operationId`, run the exact same command once more with `--retry-launch <operationId>` added. That replays the launch; a second `worktree create` without it could start a second session. Judge its reply as in step 2.
2. Otherwise, or when the replay does not settle it, look for the workspace: `<orca> worktree show --worktree branch:<branch> --json`. When it exists, look for an agent in it with `<orca> agent list --worktree branch:<branch> --json` and `<orca> terminal list --worktree branch:<branch> --json`; a terminal agent that just started may show only in the second.

Then:

- **No workspace, or a workspace without an agent:** go on with the skill in this session, with a fresh worktree in [SKILL.md](SKILL.md) step 2. Name a leftover workspace to the developer, leave it in place, and pick another branch name, since it holds `<branch>`.
- **An agent runs there:** the change is that session's. Tell the developer where it is, and, when the prompt was not confirmed as delivered, give them the prompt's text to paste if it is missing there. Then stop.
- **Still unclear:** for example because Orca does not answer. Ask the developer whether a session runs in the new workspace before doing anything else.
