# Read or recover a result

| Workflow mode | Where to read the verdict |
| --- | --- |
| No endpoint | Read the Actions job. Only `pass` makes the job succeed. |
| With an endpoint | Read `archfit/gate` from the App on the current commit. The job summary shows the check result on the runner and the upload status, when available. |

Download `archfit-result` from the Actions run to read the Engine record when one exists.
If the change deletes the policy, the result is `unknown`.
If neither side has a policy, there is no verdict. A standalone job fails. A job with an endpoint can finish without an upload.
Fork pull requests with an engine result keep the artifact but do not send the result to the App.

See the [Engine result reference](https://github.com/coupling-dev/archfit/blob/main/docs/results.md) for result fields and the [App guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#pull-request-and-comment) for GitHub check states.

## Troubleshoot an upload

| Job summary or check | Next action |
| --- | --- |
| App not installed | Install the App for this repository. For a custom endpoint, use the link in its matching setup pull request. If that link is unavailable, ask the endpoint administrator. |
| Account not admitted to the beta | Use the access request link in the summary. Another workflow run cannot grant admission. |
| No App result after installation, or a missing upload | Open the affected pull request. Select its Archfit run for the **current head**. Select **Re-run all jobs**. If GitHub no longer permits a rerun, push a new commit to the branch. |
| Waiting for an owner | Open the request named in the App check. Do not change the policy on the feature branch to make the check pass. |

## Outputs

| Output | Meaning |
| --- | --- |
| `verdict` | Engine status; empty when no check ran. |
| `envelope-file` | Path to the envelope file on the runner; empty when the report step wrote no envelope. |
| `app-status` | Final App HTTP status; `000` if there was no answer, empty if nothing was sent. |
| `app-answer` | App response as one line of JSON when available. An accepted upload is not a passing verdict. |
