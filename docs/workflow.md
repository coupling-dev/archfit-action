# Configure the workflow

Use the [first pull request walkthrough](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#check-pull-requests-on-github) to generate the workflow and policy with `archfit setup`.
To configure the workflow by hand, use the example in this guide.
The [Inputs](#inputs) section lists every input and the `id-token` permission.

The workflow that `archfit setup` writes sends results to the App. To run the check with no App account, use the [standalone check](#standalone-check).

## Standalone check

Save the example as `.github/workflows/archfit.yaml`.
Replace `main` with the name of your default branch.
Replace `<commit-sha>` and `vX.Y.Z` as [Upgrade the Action](#upgrade-the-action) explains. The `archfit setup` command writes both for you.
Keep a reviewed `.archfit.yaml` on the target branch.
The Action checks out the source. You do not need a separate checkout step.

```yaml
name: archfit
on:
  pull_request:
  push:
    branches: [main]
  merge_group:
    types: [checks_requested]

permissions:
  contents: read

jobs:
  archfit:
    runs-on: ubuntu-latest
    steps:
      - uses: coupling-dev/archfit-action@<commit-sha> # vX.Y.Z
```

This workflow has no `endpoint` input, so the Action sends nothing to the App. It needs no App account and no `id-token` permission.
The job is the gate:

| Engine status | Job |
| --- | --- |
| `pass` | Succeeds |
| `fail` or `unknown` | Fails |
| No policy on the target or in the change | Fails |

The job summary shows the status. The `archfit-result` artifact holds the Engine record.
There is no `archfit/gate` check and no owner request. To require the job, add it to a GitHub branch protection rule or ruleset as a normal required check.

The workflow that `archfit setup` writes is not this one. It has an `endpoint` and `id-token: write`, and it uploads to the App. For an account that the App has not admitted, that job can be green and prove nothing. See [Troubleshoot an upload](results.md#troubleshoot-an-upload). To get a real check without an account, replace the setup workflow with the standalone example.

## Connect the App

Add `id-token: write` under `permissions`.
Add this input to the Action step:

```yaml
with:
  endpoint: https://app.coupling.dev
```

The App expects `.github/workflows/archfit.yaml` as the top-level workflow.
Do not call this Action from a reusable workflow when you send results to the App.
For the installation, admission, and setup sequence, follow [Install and set up](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#install-and-set-up) in the App guide.
For required mode, see the [App ruleset guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#configure-the-ruleset).
The Action sends no result for a fork pull request. See [Fork pull requests](results.md#fork-pull-requests).

## Inputs

| Input | When to use it |
| --- | --- |
| `endpoint` | Use the App base URL with no trailing slash for uploads. Omit it for a job that runs locally on the runner and sends nothing. HTTPS is required except on `localhost` or `127.0.0.1`. |
| `id-token` (workflow permission, not an input) | Set `id-token: write` under `permissions` when you use `endpoint`. The Action asks GitHub for a token that proves the run to the App. Without an `endpoint`, do not set it. |
| `audience` | Omit this input for the hosted App. The default is the exact `endpoint` value. A different value does not identify this App. |
| `engine-version`, `image-digest` | Omit both inputs to use the release defaults. The Action pins the engine release and a digest per runner platform. Explicit values must match that release and platform. |

## Upgrade the Action

Use the full commit SHA, not a branch name or a tag.
If you use the App, make sure that the deployed App accepts the new Action commit and engine image digest before you update.
The `archfit setup` command writes the pin for you.
To find the pin by hand, choose a tag on the [tags page](https://github.com/coupling-dev/archfit-action/tags). A tag cannot contain its own commit SHA, so this guide names no tag.
Run this command with the tag in place of `vX.Y.Z`:

```sh
git ls-remote https://github.com/coupling-dev/archfit-action.git 'refs/tags/vX.Y.Z' 'refs/tags/vX.Y.Z^{}'
```

For an annotated tag, use the SHA on the line ending in `^{}`. That line names the commit, not the tag object.
Write the tag after the SHA in a comment, as the example does.
If you use the App, choose a commit that the [App manifest](https://github.com/coupling-dev/archfit-app/blob/main/internal/wire/manifest/manifest4.json) lists in `action_commits`.
