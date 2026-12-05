# Run a sync in CI

From the pgw docs at https://docs.pgw.sipmicro.services.

## Contents

- [Run a sync in CI](#run-a-sync-in-ci) (https://docs.pgw.sipmicro.services/config-as-code/sync-in-ci)
  - [Before you begin](#before-you-begin)
  - [Set up the pipeline](#set-up-the-pipeline)
  - [Example: GitHub Actions](#example-github-actions)
  - [How a sync decides when to ask](#how-a-sync-decides-when-to-ask)
  - [Changes between the preview and the apply](#changes-between-the-preview-and-the-apply)
  - [Handle a timeout](#handle-a-timeout)

## Run a sync in CI

*Preview a tenant file change in one pipeline step, and apply it with pgw config sync --yes after a person reviews the preview.*

`pgw config sync` applies a plan without asking when the plan only creates and updates. Without a terminal, it refuses a plan that deletes unless you pass `--yes`.

### Before you begin

- A tenant file. See [Keep a tenant in a file](https://docs.pgw.sipmicro.services/config-as-code/tenant-file).
- The `pgw` binary on the CI runner.
- A network path from the runner to pgw's admin API. Pass its URL with `--admin <url>`. The admin API serves plain HTTP, so put it behind HTTPS or a tunnel. The `pgw` command warns when `--admin` is an `http` URL to a non-loopback address, because the API key then crosses the network unencrypted.
- `PGW_API_KEY` and each secret variable that the file names, set from your CI system's secret store.

### Set up the pipeline

**Step 1. Preview the plan**

Run a dry run on every change to the file.

```bash
pgw config sync pgw.yaml --prune --dry-run --admin https://pgw-admin.example.com
```

**Step 2. Hold the apply step for review**

Use your CI system's manual approval, such as a protected environment, so that a person reads the plan before the apply step runs.

**Step 3. Apply the change**

```bash
pgw config sync pgw.yaml --prune --yes --admin https://pgw-admin.example.com
```

pgw prints the plan, then `applied`:

```text
  - user pbx.example.com/1003
+0 ~0 -1
applied
```

A pipeline that never deletes needs neither `--prune` nor `--yes`.

### Example: GitHub Actions

The following workflow previews the plan on each pull request that changes the file, and applies it on the main branch after an approval on the `pgw-production` environment.

```yaml
name: pgw tenant
on:
  pull_request:
    paths: [pgw.yaml]
  push:
    branches: [main]
    paths: [pgw.yaml]

jobs:
  preview:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pgw config sync pgw.yaml --prune --dry-run --admin "$PGW_ADMIN"
        env:
          PGW_ADMIN: ${{ vars.PGW_ADMIN }}
          PGW_API_KEY: ${{ secrets.PGW_API_KEY }}
          PGW_PASSWORD_1001: ${{ secrets.PGW_PASSWORD_1001 }}

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: pgw-production
    steps:
      - uses: actions/checkout@v4
      - run: pgw config sync pgw.yaml --prune --yes --admin "$PGW_ADMIN"
        env:
          PGW_ADMIN: ${{ vars.PGW_ADMIN }}
          PGW_API_KEY: ${{ secrets.PGW_API_KEY }}
          PGW_PASSWORD_1001: ${{ secrets.PGW_PASSWORD_1001 }}
```

### How a sync decides when to ask

| Plan | In a terminal | Without a terminal, such as in CI |
|---|---|---|
| Creates and updates only | Applies without asking | Applies without asking |
| Deletes, without `--yes` | Asks `Apply these changes? [y/N]` | Refuses, and changes nothing |
| Deletes, with `--yes` | Applies without asking | Applies without asking |
| Any plan, with `--dry-run` | Prints the plan and changes nothing | Prints the plan and changes nothing |

Without a terminal and without `--yes`, pgw prints a plan that deletes and then stops:

```text
  - user pbx.example.com/1003
+0 ~0 -1
pgw: deleting needs confirmation; run in a terminal or pass --yes
```

pgw exits with status 0 when it applies the plan, prints `nothing to change`, or finishes a dry run. A wrong flag, a missing argument, a missing API key, or an `--admin` value that isn't an `http` or `https` URL exits with status 2. Any other error, a refused confirmation included, exits with status 1.

### Changes between the preview and the apply

Between the preview and the apply, someone else could change the tenant. Within one run, pgw catches this for a plan that deletes. It plans again inside the transaction, and if the result differs from the plan that it printed, it applies nothing and says `the configuration changed since the preview; run sync again`.

This check covers a single run. A dry run in one job and an apply in a later job are two runs, so the applied plan can differ from the preview that the reviewer saw. Keep the apply job's output, so that you can compare the plan that it printed with the one that the reviewer approved.

### Handle a timeout

`pgw config sync` waits up to 3 minutes for pgw. When the command gets no answer, it reports that the sync may have been applied, because pgw finishes a plan that it started to apply. Run the sync again. It changes only what still differs.
