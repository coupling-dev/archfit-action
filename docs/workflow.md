# Configure the workflow

Use the [first pull request walkthrough](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#check-pull-requests-on-github) to generate the workflow and policy with `archfit setup`.
To configure the workflow by hand, use the example in this guide.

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

Only an engine `pass` makes the job succeed. No result goes to the App.

## Connect the App

Add `id-token: write` under `permissions`.
Add this input to the Action step:

```yaml
with:
  endpoint: https://app.coupling.dev
```

The App expects `.github/workflows/archfit.yaml` as the top-level workflow.
Do not call this Action from a reusable workflow when you send results to the App.
See [App setup](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#install-and-set-up) for installation and admission.
For required mode, see the [App ruleset guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#configure-the-ruleset).
The Action sends no result for a fork pull request. See [Fork pull requests](results.md#fork-pull-requests).

## Inputs

| Input | When to use it |
| --- | --- |
| `endpoint` | Use the App base URL with no trailing slash for uploads. Omit it for a job that runs locally on the runner and sends nothing. HTTPS is required except on `localhost` or `127.0.0.1`. |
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
