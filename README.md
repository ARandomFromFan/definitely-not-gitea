# definitely-not-gitea

> Gitea wearing GitHub as a disguise to borrow its runners.

This repository contains one GitHub Actions workflow. It lets a Gitea instance run Actions
jobs on GitHub-hosted Ubuntu, Windows or macOS VMs instead of on its own hardware.

## What it does

1. A Gitea job opts in with a label from the bridge's runner label map, for example
   `runs-on: github-hosted`, `github-hosted-windows` or `github-hosted-macos`.
2. A `workflow_job` webhook tells a bridge service on the Gitea host that the job is waiting.
3. The bridge triggers this repository's workflow with the Gitea job id, attempt number,
   runner label and target runner OS.
4. The workflow downloads `gitea-runner` 6.2.0 for the selected OS, registers an ephemeral,
   instance-scoped runner against the Gitea instance with the requested label, runs exactly
   one job, and deregisters itself if it never picked up a task.
5. The job uses the Gitea instance's shared actions cache.

## Repository secrets

Set these under **Settings → Secrets and variables → Actions**:

| Secret | Used for |
|---|---|
| `GITEA_URL` | Base URL of the Gitea instance, without a trailing slash |
| `CACHE_URL` | Full URL of the shared actions cache, without a trailing slash |
| `GITEA_ADMIN_TOKEN` | Minting runner registration tokens and deregistering unfetched runners |
| `CACHE_SECRET` | Authenticating to the shared actions cache |

## Notes

- The workflow must stay on the default branch (`main`) and is only invoked via
  `workflow_dispatch`.
- The instance and cache URLs are not hard-coded: Gitea API calls and runner registration
  use `GITEA_URL`, and the cache endpoint uses `CACHE_URL`.
- The runner is instance-scoped: any repository on the Gitea instance that uses a label
  from the bridge's map can land a job on a GitHub VM through this repo.
- `runner_os` must be `ubuntu-24.04`, `windows-latest` or `macos-latest`, and
  `gitea_label` must match `[A-Za-z0-9._-]+`. The workflow rejects anything else before
  downloading, registering or deregistering anything.
- Register, daemon and deregister steps use `bash` on Linux/macOS and `pwsh` on Windows.
  The config step uses `umask 077` on Unix and an explicit `icacls` ACL on Windows; the
  runner binary is verified against its published SHA-256 on every OS.
- Jobs run in host mode on the GitHub VM, so their steps can read `runner.yml` and the
  cache secret. Treat any job that runs on these labels as trusted with `CACHE_SECRET`.
- Jobs can also reach `GITEA_ADMIN_TOKEN` on every OS: Ubuntu and macOS GitHub runners
  give jobs passwordless `sudo`, Windows runners run as administrator, and `gitea-runner`
  lives in the user-writable `$RUNNER_TEMP/bin` directory before the `if: always()`
  deregister step runs with `GITEA_ADMIN_TOKEN` in its environment. Treat any job on these
  labels as trusted with `GITEA_ADMIN_TOKEN` too.
