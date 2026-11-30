# Archfit Action

The Action runs the Archfit engine on your GitHub Actions runner. It can send the result to the Archfit App. The App publishes the `archfit/gate` check. **A green Actions job does not mean that the architecture check passed.**

- **Start checks on a repository:** follow [Try it on your pull request](https://github.com/coupling-dev/archfit/blob/main/docs/try-it-on-your-pull-request.md). Use `archfit setup` to generate the workflow.
- **Answer a request or require a check:** see the [App user guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md).
- **Configure a workflow manually:** use the example below. For contributor rules and test commands, see [AGENTS.md](AGENTS.md).

## Workflow

Save the workflow as `.github/workflows/archfit.yaml`. Use the repository's default branch in place of `main`. The Action checks out the source itself.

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
  id-token: write

jobs:
  archfit:
    runs-on: ubuntu-latest
    steps:
      - uses: coupling-dev/archfit-action@6269d23e84f66aab36681b5dd8a5ec2ca793e623 # v0.10.1
        with:
          endpoint: https://app.coupling.dev
```

Pin the full commit SHA that your App accepts. The example uses the released `v0.10.1` commit. Before an upgrade, verify that the App manifest lists the new Action commit and engine image digests. Do not substitute a moving branch or an image tag.

| Input | When to use it |
| --- | --- |
| `endpoint` | Use the App base URL with no trailing slash for uploads. Omit it for a job that runs locally on the runner and sends nothing. HTTPS is required except on `localhost` or `127.0.0.1`. |
| `audience` | Normally omit it. The default is the exact `endpoint` value. A different value does not identify this App. |
| `engine-version`, `image-digest` | Normally omit both. The Action pins the engine release and a digest per runner platform. Explicit values must match that release and platform. |

To find the commit for the release tag, run:

```sh
git ls-remote https://github.com/coupling-dev/archfit-action.git 'refs/tags/v0.10.1' 'refs/tags/v0.10.1^{}'
```

For an annotated tag, use the SHA on the line ending in `^{}`. That line names the commit, not the tag object.

## What the check does

The Action accepts `pull_request`, branch `push`, and `merge_group` (`checks_requested` against the default branch). It refuses other events, including `pull_request_target` and `workflow_dispatch`. The App's pull request check applies to pull requests into the default branch.

Each run fetches the target branch again. The engine checks the pull request head, pushed commit, or merge group commit against the target policy. A feature branch cannot authorize its own policy change. If the change deletes the policy, the result is `unknown`. If neither side contains a policy, the Action has no verdict. An App-connected job can finish without uploading. A standalone job fails.

The container receives no GitHub credentials. The Action saves `archfit-result` before upload. Fork pull requests keep the artifact but cannot upload to the App. The App verifies the upload against its manifest and GitHub data; the envelope alone is not an attestation.

## Read the result

**With an endpoint:** read the App check for the current commit. The job summary reports whether the App received the result. The engine reports `pass`, `fail`, or `unknown`; the App can also report `waiting` while an owner answers.

**Without an endpoint:** the Action sends nothing. Only a passing verdict succeeds. This mode does not produce an App check.

| Job summary or check | Next action |
| --- | --- |
| App not installed | Install the App for this repository. For a custom endpoint, use the link in its matching setup pull request. If that link is unavailable, ask the endpoint administrator. |
| Account not admitted to the beta | Use the access request link in the summary. Another workflow run cannot grant admission. |
| No App result after installation, or a missing upload | Open the affected pull request. Select its Archfit run for the **current head**. Choose **Re-run all jobs**. If GitHub no longer permits a rerun, push a new commit to the branch. |
| Waiting for an owner | Open the request named in the App check. Do not change the policy on the feature branch to make the check pass. |

## Action outputs

| Output | Meaning |
| --- | --- |
| `verdict` | Engine status; empty when no check ran. |
| `envelope-file` | Path to the envelope file on the runner; empty when the report step wrote no envelope. |
| `app-status` | Final App HTTP status; `000` if there was no answer, empty if nothing was sent. |
| `app-answer` | App response as one line of JSON when available. An accepted upload is not a passing verdict. |
