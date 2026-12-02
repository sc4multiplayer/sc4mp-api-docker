# CLAUDE.md

This is the SC4MP API Dockerizer of the SimCity 4 Multiplayer Project: a Docker image that runs the SC4MP API (sc4mp-api).

## This repository

- `Dockerfile` builds the image; `startup.sh` and `update.sh` start and update the API inside it.
- Keep existing settings and environment variables working, since running servers use them.

## Rules for every SC4MP repository

These come from the project's owner (kegsmr). Follow them in every change, comment and pull request.

- **Gather context before starting any work.** Read as much as the task needs before changing anything: the code involved and the code
  that calls it, this file, README.md, CONTRIBUTING.md and other documentation, the issue or PR and its discussion, related issues and PRs,
  the git history of the lines you're changing (git log, git blame), and the tests. Changes that span repositories (eg. the launcher,
  the server and the DLL) need the other repositories read too. If something still isn't clear, ask instead of guessing.
- **Never merge or close pull requests**, and don't close issues either. The owner does that.
- **Never change version numbers**, and don't suggest any: not in code, PR titles, branch names, release notes or anywhere else. The owner decides them.
- **Keep changes small and focused.** Change only what the task needs, and follow the code and file structure that's already there.
- **Keep it simple.** Pick the simplest fix that works. Don't add options, layers or helpers the task doesn't need.
- **Keep bug fixes minimal.** Fix the bug and nothing else. Leave unrelated cleanups for their own issue.
- **Check how the old code handled it first.** Read the git history of the area (git log, git blame) before changing it,
  so you don't undo something that was there for a reason.
- **Share code, don't copy it.** If the code you need already exists, reuse it. If two places need the same code, move it somewhere both can use.
- **Follow the existing conventions:** names, file layout, settings and patterns that are already in the code.
- **Keep logs and comments short.** One short line is better than a paragraph.
- **Test visible changes on Windows** and show screenshots. If you can't run Windows, say so instead of skipping it quietly.
- **Style:** tabs for indentation. No inline ifs or ternaries (`a if b else c`, `x ? y : z`): write a plain if/else.
- **Comments and docstrings** are in plain, simple language with no jargon. They say *why* the code is there, not *what* it does, so anyone can review it. Split long comments into short lines.
- **Python is 3.8**, the last version that runs on Windows 7. Don't use newer syntax or modules. Don't add an external module without the owner's approval; one that's optional must fail gracefully when it isn't installed (see CONTRIBUTING.md in sc4mp-client).
- **Issues and pull requests:** work starts from an issue. Name the branch and the PR title `<issue number>-<short-slug>` (eg. `451-refresh-in-game`), put "Closes #<issue>" in the PR description, and assign the PR to kegsmr.
- **Bug fixes go to main.** A long-running feature branch gets main merged into it; don't open separate bug-fix PRs against a feature branch.
- **Show that it works:** say how the change was tested, with test output, and screenshots for anything visible.
- **Never put passwords, tokens or other secrets** in code, logs, comments or PRs.
