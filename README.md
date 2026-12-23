# definitely-not-gitea

> Gitea or Forgejo wearing GitHub as a disguise to borrow its runners.

This repository contains one GitHub Actions workflow. It lets a Gitea or Forgejo instance
run Actions jobs on GitHub-hosted Ubuntu, Windows or macOS VMs instead of on its own
hardware.

## What it does

1. A Gitea or Forgejo job opts in with a label from the bridge's runner label map, for
   example `runs-on: github-hosted`, `github-hosted-windows` or `github-hosted-macos`.
2. A `workflow_job` webhook tells a bridge service on the instance host that the job is waiting.
3. The bridge triggers this repository's workflow with the job id, attempt number, runner
   label, target runner OS and runner flavor.
4. The workflow downloads `gitea-runner` 6.2.0 or `forgejo-runner` 13.3.0 for the selected
   flavor, registers an ephemeral, instance-scoped runner against the instance with the
   requested label, runs exactly one job, and deregisters itself if it never picked up a task.
5. The job uses the instance's shared actions cache.

## Repository secrets

Set these under **Settings → Secrets and variables → Actions**:

| Secret | Used for |
|---|---|
| `GITEA_URL` | Base URL of the Gitea or Forgejo instance, without a trailing slash |
| `CACHE_URL` | Full URL of the shared actions cache, without a trailing slash |
| `GITEA_ADMIN_TOKEN` | Creating/minting runners and deregistering unfetched runners |
| `CACHE_SECRET` | Authenticating to the shared actions cache |

The secret names are the same for both flavors.

## Notes

- The workflow must stay on the default branch (`main`) and is only invoked via
  `workflow_dispatch`.
- The instance and cache URLs are not hard-coded: Gitea/Forgejo API calls and runner
  registration use `GITEA_URL`, and the cache endpoint uses `CACHE_URL`.
- The runner is instance-scoped: any repository on the Gitea or Forgejo instance that uses
  a label from the bridge's map can land a job on a GitHub VM through this repo.
- `runner_os` must be `ubuntu-24.04`, `windows-latest` or `macos-latest`,
  `runner_flavor` must be `gitea` or `forgejo`, and `gitea_label` must match
  `[A-Za-z0-9._-]+`. The workflow rejects anything else before downloading, registering or
  deregistering anything.
- `runner_flavor` defaults to `forgejo`, which uses Forgejo Runner and Forgejo's admin
  runner API and requires Forgejo 15 or newer. Set it to `gitea` for a Gitea instance.
  Official Forgejo Runner releases are Linux-only, so `forgejo` also requires
  `runner_os: ubuntu-24.04`. Forgejo Runner defaults labels to Docker, so the workflow
  registers `gitea_label` as `<gitea_label>:host` to keep jobs in host mode. The config uses
  Gitea's `cache.external_secret` or Forgejo's `cache.secret` accordingly, and Forgejo runs
  with `forgejo-runner one-job --wait`.
- Register, run and deregister steps use `bash` on Linux/macOS and `pwsh` on Windows.
  The config step uses `umask 077` on Unix and an explicit `icacls` ACL on Windows; the
  runner binary is verified against its published SHA-256 on every OS.
- Jobs run in host mode on the GitHub VM, so their steps can read `runner.yml` and the
  cache secret. Treat any job that runs on these labels as trusted with `CACHE_SECRET`.
- Jobs can also reach `GITEA_ADMIN_TOKEN` on every OS: Ubuntu and macOS GitHub runners
  give jobs passwordless `sudo`, Windows runners run as administrator, and the runner
  binary (`gitea-runner` or `forgejo-runner`) lives in the user-writable `$RUNNER_TEMP/bin`
  directory before the `if: always()` deregister step runs with `GITEA_ADMIN_TOKEN` in its
  environment. Treat any job on these labels as trusted with `GITEA_ADMIN_TOKEN` too.
