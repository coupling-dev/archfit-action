# Action architecture

The Action runs the Engine on the GitHub Actions runner. It does not decide owner requests or publish `archfit/gate`.

1. [`prepare.sh`](../scripts/prepare.sh) validates the event and names the commit to check. Supported events are `pull_request`, branch `push`, and `merge_group` with `checks_requested` for the default branch. The Action refuses other events, including `pull_request_target` and `workflow_dispatch`.
2. [`run.sh`](../scripts/run.sh) reads the target branch tip from the checkout. It runs the pinned Engine image once. It checks the pull request head, pushed commit, or merge group head. The engine compares the change from the merge base and uses the target policy. A feature branch cannot authorize its own policy change.
3. [`action.yml`](../action.yml) saves the result as `archfit-result` when the Action has a result. The artifact step comes before the upload to the App.
4. [`report.sh`](../scripts/report.sh) sends the result and its envelope if the workflow has an endpoint and is eligible to upload. The App uses the envelope, its release manifest, and GitHub data to verify the upload. The envelope alone is not an attestation.

The Action does not pass GitHub credentials to the Engine container. The checkout can still contain code that analyzer tools execute. See the [Engine trust limits](https://github.com/coupling-dev/archfit/blob/main/docs/evidence.md#analyzer-trust-boundary).

For implementation boundaries and tests, see [the contributor instructions](../AGENTS.md).
