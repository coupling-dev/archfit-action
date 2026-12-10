# Read or recover a result

| Workflow mode | Where to read the verdict |
| --- | --- |
| No endpoint | Read the Actions job. Only `pass` makes the job succeed. |
| With an endpoint | Read `archfit/gate` from the App on the current commit. The job summary shows the check result on the runner and the upload status, when available. For a fork pull request, see [Fork pull requests](#fork-pull-requests). |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/status-dark.svg">
    <img src="assets/status-light.svg" alt="Four statuses. pass, exit 0: the change adds nothing that a rule forbids, so you merge as usual. fail, exit 1: the change adds an error, or an exception expired, so you fix it or ask an owner. unknown, exit 2: there is no verdict because of the base, the policy, a tool, or an import, and it is not a pass, so you do what next: says. waiting, only in the Archfit App in required mode: an open request covers each error, so you wait for the owner. In advisory mode, archfit/gate reports on each pull request and no ruleset requires it. In required mode, a branch ruleset blocks the merge until the status is pass." width="900">
  </picture>
</p>

Download `archfit-result` from the Actions run to read the Engine record when one exists.
If the change deletes the policy, the result is `unknown`.
If neither side has a policy, there is no verdict. A standalone job fails. A job with an endpoint can finish without an upload.

## Standalone job on the setup pull request

The setup pull request adds `.archfit.yaml` to a target branch that has none. The job checks it with that first policy. This result is not an owner approval.
The job succeeds on `pass`. It fails on `fail` and on `unknown`. The job summary shows the checked commit, the target, the Engine, and the status.
If the pull request adds no policy, the job logs a notice, writes no job summary, and fails.
For the policy that each change uses, see [Policy used by the check](architecture.md#policy-used-by-the-check).

For what each status means, see [Statuses](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#statuses) in the Engine guide. See the [Engine result guide](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#read-the-result) for result fields and the [App guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#pull-request-and-comment) for GitHub check states.

## Fork pull requests

The Action checks a fork pull request but never sends its result to the App. The job log, the job summary, and the `archfit-result` artifact hold the result.

| Workflow mode | Job result for a fork pull request |
| --- | --- |
| No endpoint | The job is the gate. A `fail` or `unknown` result fails the job. |
| With an endpoint | The job succeeds for every status, including `fail` and `unknown`. The Action sends nothing. |

A green job on a fork pull request with an endpoint does not mean `pass`. Read the `Status` line in the job summary, or download `archfit-result` and read `status`.
To get a gated `archfit/gate` check, push the reviewed branch to the base repository and open the pull request from it.
See the [App guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#pull-request-and-comment) for GitHub check states.

## Troubleshoot an upload

| Job summary or check | Next action |
| --- | --- |
| App not installed | Install the App for this repository. For a custom endpoint, use the link in its matching setup pull request. If that link is unavailable, ask the endpoint administrator. |
| Account not admitted to the beta | Use the access request link in the summary. Another workflow run cannot grant admission. |
| No App result after installation, or a missing upload | Open the affected pull request. Select its Archfit run for the **current head**. Select **Re-run all jobs**. If GitHub no longer permits a rerun, push a new commit to the branch. |
| [Waiting for an owner](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#statuses) | Open the request named in the App check. Do not change the policy on the feature branch to make the check pass. |

## Outputs

| Output | Meaning |
| --- | --- |
| `verdict` | Engine status; empty when no check ran. |
| `envelope-file` | Path to the envelope file on the runner; empty when the report step wrote no envelope. |
| `app-status` | Final App HTTP status; `000` if there was no answer, empty if nothing was sent. |
| `app-answer` | App response as one line of JSON when available. An accepted upload is not a passing verdict. |
