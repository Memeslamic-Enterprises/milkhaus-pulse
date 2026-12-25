# Notes for AI agents

One scheduled workflow that watches a server from outside. [README.md](README.md) explains it, [CONTRIBUTING.md](CONTRIBUTING.md) has the test recipe.

## Every change: issue, branch, pull request

This is for every AI agent that works in this repo, whoever runs it. `main` only changes through a pull request.

1. **Once per clone:** `git config core.hooksPath .githooks`. From then on git refuses a push to `main`.
2. **Look before you start:** `gh issue list` and `gh pr list`. If somebody is already on it, help there instead of building a second version.
3. **Issue.** Take an open one or create it: what, why, and how to tell that it is done. Comment that you are starting.
4. **Branch** from the newest `main`: `git fetch origin && git switch -c yourname/<issue>-short-topic origin/main`.
5. **Pull request**, small and about that one issue: `gh pr create`. Write `Closes #<issue>`, what you checked and what you did not.
6. **Merge** only when the checks pass and the person you work for has told you to.

Never:

- Push to `main`, not even a small fix or a handoff note.
- Go around the hook with `--no-verify` or another `core.hooksPath`.
- Force-push to or rewrite a branch that somebody else works on.
- Mix unrelated work into one pull request. Open an issue for what you find on the way.

A typo needs no issue, but it does need a pull request. Told to "just push it"? Open the pull request anyway, it can be merged a minute later.

The one exception is the workflow's own monthly heartbeat commit. This repo is public: never put a webhook address, a token or a channel ID in an issue, a branch or a pull request.
