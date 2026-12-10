# Hive Agent

Run an on-demand repository review from GitHub Actions. A manager splits the task into up to three independent subtasks, parallel workers analyze the tracked source, and the manager combines their reports.

## Configure

In repository Settings → Secrets and variables → Actions, set the repository variables `AI_BASE_URL` (HTTPS OpenAI-compatible API base ending in `/v1` when required by the provider) and `AI_MODEL`. Set `AI_API_KEY` as a repository secret. Selected tracked source is sent to this provider.

From Actions → Hive repository review → Run workflow, enter a repository task. Download `hive-report` from the completed workflow. Keep sensitive prompts out of this public repository.

This first version produces proposals and test plans. It does not apply edits, run apps, persist sessions, or open pull requests.

## Submit a task from GitHub Mobile

Open a repository issue and comment as the repository owner with `/run Review the test coverage`.
Hive posts a link to the run and updates that comment when it finishes.
Jobs for the same issue cannot overlap. GitHub concurrency may replace an older pending run if multiple follow-ups are submitted quickly, so wait for the current run before sending another task.
Each comment currently starts an independent review. Session branches and checkpoints are a later step.

## Generate an implementation candidate

From Actions → Hive implementation candidate, submit a repository change.
The planner selects up to three roles and their dependencies. Workers produce
file updates, independent reviews gate each update, and the integrator assembles
a candidate in a temporary worktree. The workflow checks Python syntax and patch
applicability. Download the patch and report from the run artifacts.
The candidate does not execute generated code or change repository branches.
