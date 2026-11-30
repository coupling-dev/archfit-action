# Configure the workflow

Use the [first pull request walkthrough](https://github.com/coupling-dev/archfit/blob/main/docs/try-it-on-your-pull-request.md) to generate the workflow and policy with `archfit setup`.
To configure the workflow by hand, use the example in this guide.

## Standalone check

Save the example as `.github/workflows/archfit.yaml`.
Replace `main` with the name of your default branch.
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
      - uses: coupling-dev/archfit-action@6269d23e84f66aab36681b5dd8a5ec2ca793e623 # v0.10.1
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

## Inputs

| Input | When to use it |
| --- | --- |
| `endpoint` | Use the App base URL with no trailing slash for uploads. Omit it for a job that runs locally on the runner and sends nothing. HTTPS is required except on `localhost` or `127.0.0.1`. |
| `audience` | Omit this input for the hosted App. The default is the exact `endpoint` value. A different value does not identify this App. |
| `engine-version`, `image-digest` | Omit both inputs to use the release defaults. The Action pins the engine release and a digest per runner platform. Explicit values must match that release and platform. |

## Upgrade the Action

Use the full commit SHA, not a branch name or a tag.
If you use the App, make sure that the deployed App accepts the new Action commit and engine image digest before you update.
The example pins `v0.10.1`. To find the commit for that tag, run:

```sh
git ls-remote https://github.com/coupling-dev/archfit-action.git 'refs/tags/v0.10.1' 'refs/tags/v0.10.1^{}'
```

For an annotated tag, use the SHA on the line ending in `^{}`. That line names the commit, not the tag object.
