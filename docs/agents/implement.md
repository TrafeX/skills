# implement

Settings for the `trafex:implement` skill.

- Remote: `upstream`
- Base branch: `main`
- Full checks: `bash -n plugins/trafex/skills/preview/preview.sh && python3 -c 'import ast,sys; ast.parse(open(sys.argv[1]).read())' plugins/trafex/scripts/publish-tickets && bash -n plugins/trafex/scripts/watch-ci && bash -n plugins/trafex/scripts/tests/watch-ci-test && plugins/trafex/scripts/tests/watch-ci-test`
- Conventions: `AGENTS.md` (commits: an imperative subject that says what the change does, as in `git log`)
- External APIs: GitHub (`gh`), GitLab (`glab`)

## Vocabulary

- Files under `plugins/trafex/upstream/` are vendored unchanged; a change never edits them.
