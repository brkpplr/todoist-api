# Todoist API Agent Guide

Read [README.md](README.md) before changing behavior. This is a Python CLI for Todoist task automation; Markdown/Scrum synchronization is listed as future work, not a current feature.

## Current workflow

- `main.py` owns argument dispatch; `script_modules/` owns requests, scheduling, file handling, and Markdown generation; `todoist_data_structures/` defines project, section, and task objects.
- The application reads `.data/api_data.json` from the current working directory and expects a `token` field. Keep it local and ignored; never commit credentials or task data. The tracked `.bin.sh` points to an obsolete checkout path, so invoke `python main.py` from this repository root instead.
- The current command dispatch supports `help`/`-h`, `sync -v`, `save`, `shift <offset>`, `spawn -t <amount> <task_name> <project> <section> <due>`, and `test_tasks`. The `-p` and `-s` spawn branches only collect names; they do not create a project or section. The implementation also uses the active Todoist API, so do not run live task mutations without authorization.
- No dependency manifest or automated test suite is tracked. `requests` is used by the API modules; `json` is from the Python standard library. For local syntax checks use `python -m py_compile main.py script_modules/*.py todoist_data_structures/*.py`.

## Branch and Commit Constitution

Follow the [canonical Branch and Commit Constitution](https://github.com/brkpplr/code/blob/main/BRANCH_AND_COMMIT_CONSTITUTION.md):

1. Use `local-setup-<machine-name>-machine` as the only work branch for each machine and repository; keep new work off local `main`.
2. Before editing for new work and submission, fetch `origin/main` and fast-forward local `main` to it; never rewrite local `main`. Read-only investigation and Law 6 recovery may come first. Resolve divergence without rewriting history before continuing the affected operation.
3. Merge refreshed `main` into the machine branch before editing for new work and submission; do not merge or push topic branches through this workflow.
4. Commit each coherent unit separately and identify it with `owner/repo#number` when an issue exists; otherwise name the concrete fix or initiative. Keep unrelated work out of the commit.
5. Promptly push every committed checkpoint to `origin` on the machine branch. Include all task work in a pull request targeting `main`; reuse an existing PR when applicable. Verify the remote branch includes all intended commits and the PR is open with the correct head and base. Leave it open for review and do not merge unless explicitly asked; never push directly to `main`.
6. Investigate dirty work and recover as authorized under Law 6; preserve unknown, sensitive, unfinished, or active changes. Do not overwrite, discard, automatically stash, or rewrite history. If recovery is unsafe, stop the affected operation and continue independent work.
7. Use the canonical clone at `<vault-root>/<repo-name>` for existing-branch analysis; do not create an extra clone or worktree, and stop and ask if the canonical clone is unavailable. Before switching away, confirm the machine branch is clean, push its local commits, and verify its remote tip matches. Analyze on the existing branch; if changes are authorized there, commit traceably and verify the remote branch contains them. If publication is blocked or unauthorized, stop and report it. Switch back to the machine branch and verify it is checked out; if blocked, return when safe and never switch away from uncommitted work.

For this repository, use `oltra --local-setup --machine <machine-name> --repo todoist-api`, `oltra --merge-local-setup --machine <machine-name> --repo todoist-api`, and `oltra --submit-local-setup --machine <machine-name> --repo todoist-api`. The checkpoint push is `git push origin HEAD:refs/heads/local-setup-<machine-name>-machine`.
