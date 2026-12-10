# Archfit Action

**Architecture drift, caught at the pull request.**

The Archfit Action runs the engine check in pull request CI. With the App, it uploads the result so that `archfit/gate` can show it.
Tests can pass when a pull request adds a dependency that the repository policy does not allow.
Archfit checks the change against the target policy and reports the rule and the next step.
Run the Action on its own, or connect the App to let policy owners answer requests.

**[Add the workflow](docs/workflow.md)** · [Find your result](docs/results.md) · [All documentation](docs/README.md)

## One failure, two places to read it

```mermaid
flowchart TD
    result["Engine result: fail"]
    result -->|Standalone| job["Actions job fails"]
    result -->|With the App| gate["Read archfit/gate on the current commit"]
```

Without an `endpoint`, the job fails unless the result is `pass`.
With an `endpoint`, the Action sends eligible results to the App. A green job does not mean that the architecture check passed.
A fork pull request is not eligible. See [Fork pull requests](docs/results.md#fork-pull-requests).

## Workflow

Use the [standalone example](docs/workflow.md#standalone-check) to start without an App installation. For the job on the setup pull request, see [Standalone job on the setup pull request](docs/results.md#standalone-job-on-the-setup-pull-request).
For an App-connected trial, use the [first pull request walkthrough](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#check-pull-requests-on-github).
For every input and the `id-token` permission, see [Inputs](docs/workflow.md#inputs).

[Archfit CLI](https://github.com/coupling-dev/archfit) · [Archfit App](https://github.com/coupling-dev/archfit-app) · [Changelog](CHANGELOG.md)
