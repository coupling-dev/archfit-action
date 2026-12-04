# Action architecture

The Action runs the Engine on the GitHub Actions runner. It does not decide owner requests or publish `archfit/gate`.

1. [`prepare.sh`](../scripts/prepare.sh) validates the event and names the commit to check. Supported events are `pull_request`, branch `push`, and `merge_group` with `checks_requested` for the default branch. The Action refuses other events, including `pull_request_target` and `workflow_dispatch`.
2. [`run.sh`](../scripts/run.sh) reads the target branch tip from the checkout. It runs the pinned Engine image once. It checks the pull request head, pushed commit, or merge group head. The Engine compares the change from the merge base. See [Policy used by the check](#policy-used-by-the-check).
3. [`action.yml`](../action.yml) saves the result as `archfit-result` when the Action has a result. The artifact step comes before the upload to the App.
4. [`report.sh`](../scripts/report.sh) sends the result and its envelope if the workflow has an endpoint and is eligible to upload. The App uses the envelope, its release manifest, and GitHub data to verify the upload. The envelope alone is not an attestation.

## Policy used by the check

The Action selects the policy from the change and from the target branch tip.

| The change | Policy the Engine uses | Result |
| --- | --- | --- |
| Leaves `.archfit.yaml` alone | The copy on the target tip. The Action passes it with `--policy`. | `pass` or `fail` |
| Edits `.archfit.yaml` when the target has one | The checkout file. The Engine compares it with the target tip. | `unknown`. The record names the restore command. |
| Adds `.archfit.yaml` when the target has none (first policy) | The checkout file, which is the policy of the change. | `pass` or `fail`, judged with the policy of the change |
| Is a push at the target tip | The checkout file, which is the file of the tip. | `pass` or `fail` |
| Deletes `.archfit.yaml` | None. The Action does not run the Engine. | `unknown` |
| Has no policy on the target tip or in the change | None. The Action does not run the Engine. | No result |

A result in the table can also be `unknown` for another cause, such as a base, tool, or import problem. See the [Engine statuses](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#statuses).

An edit to an existing policy cannot pass on the feature branch. The Engine reports `unknown` until the target has the same file.

For a first policy, the target has no policy to compare with. The Engine judges the code with the policy that the change adds. This result is not an owner approval.
With the App, a repository administrator who is named as an owner approves the first policy in a separate step. See [Answer a request](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#answer-a-request).

The Action does not pass GitHub credentials to the Engine container. The checkout can still contain code that analyzer tools execute. See the [Engine trust limits](https://github.com/coupling-dev/archfit/blob/main/docs/languages.md#analyzer-trust-boundary).

For implementation boundaries and tests, see [the contributor instructions](../AGENTS.md).
