That log line means the job itself is ready to run, but no eligible runner has started it yet.

What each part means:

- `Evaluating build.if ... Result: true` means the job's `if:` condition passed.
- `Requested labels: ubuntu-latest` means the job is asking for a GitHub-hosted Linux runner with `runs-on: ubuntu-latest`.
- `Waiting for a runner to pick up this job...` means the job is still queued.

If this is blocking your workflow, check these points:

1. Confirm the workflow really uses a GitHub-hosted runner

In `.github/workflows/pages.yml`, look for something like:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

If it says `ubuntu-latest`, that targets a standard GitHub-hosted runner. Supported labels include `ubuntu-latest`, `ubuntu-24.04`, and others in **[Choosing the runner for a job](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job)**.

2. If you intended to use a self-hosted runner, update `runs-on`

A self-hosted runner will not pick up a job that requests only `ubuntu-latest`. Self-hosted runners are targeted with labels such as:

```yaml
runs-on: [self-hosted, linux, x64]
```

or with a runner group:

```yaml
runs-on:
  group: build-runners
```

You can review the available repository runners under `Repository > Actions > Runners`. The routing rules and examples are in **[Using self-hosted runners in a workflow](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow)**.

3. If you expected a GitHub-hosted runner, the job is most likely queued

Inference: with `Requested labels: ubuntu-latest`, the most likely cause is that the workflow is waiting in the GitHub-hosted runner queue rather than failing workflow syntax or `if:` evaluation.

In that case:

- wait a few minutes and refresh the run
- re-run the job if it stays queued unusually long
- check whether other jobs in the repository are also stuck waiting

4. Check whether your repository is restricted to specific runners

If your repository or organization is configured to use runner groups or self-hosted runners for some jobs, make sure the workflow's `runs-on` matches runners that are actually available to that repository.

5. Verify the label is valid for the runner type you want

For GitHub-hosted Linux runners, `ubuntu-latest` is a valid label.
For self-hosted runners, use self-hosted labels or groups instead of GitHub-hosted labels.

A quick decision guide:

- If you want GitHub-hosted runners: keep `runs-on: ubuntu-latest` and wait for the queue to clear.
- If you want your own runner machine: change `runs-on` to self-hosted labels or a runner group.
- If only this repository is affected and jobs stay queued for a long time, contact support at [https://support.github.com/contact](https://support.github.com/contact).

Example fixes:

GitHub-hosted:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

Self-hosted:
```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, x64]
```

Runner group:
```yaml
jobs:
  build:
    runs-on:
      group: build-runners
```

If you share the `build` job from `.github/workflows/pages.yml`, especially its `runs-on` line, I can narrow down whether this is just queueing or a runner selection mismatch.
