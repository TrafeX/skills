# AGENTS.md

## Plugin version

Every commit that changes a file under `plugins/<plugin>/` also bumps `version` in that plugin's `.claude-plugin/plugin.json`, in the same commit. An installed plugin is a cached copy that only updates when the version changes (see `README.md`). Bump the minor version when the way of working changes, the patch version for a wording fix that changes no behaviour.

## Way of working

Every change to this repo, including skill text, goes through `trafex:implement`. When that skill is not loaded in the session, read `plugins/trafex/skills/implement/SKILL.md` from this checkout and follow it.
