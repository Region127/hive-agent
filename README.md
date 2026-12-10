# Hive Agent

Run an on-demand repository review from GitHub Actions. A manager splits the task into up to three independent subtasks, parallel workers analyze the tracked source, and the manager combines their reports.

## Configure

In repository Settings → Secrets and variables → Actions, set the repository variables `AI_BASE_URL` (HTTPS OpenAI-compatible API base ending in `/v1` when required by the provider) and `AI_MODEL`. Set `AI_API_KEY` as a repository secret. Selected tracked source is sent to this provider.

From Actions → Hive repository review → Run workflow, enter a repository task. Download `hive-report` from the completed workflow. Keep sensitive prompts out of this public repository.

This first version produces proposals and test plans. It does not apply edits, run apps, persist sessions, or open pull requests.
