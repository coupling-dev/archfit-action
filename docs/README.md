# Archfit Action documentation

**Architecture drift, caught at the pull request.**

The Archfit Action runs the engine check in pull request CI. With the App, it uploads the result so that `archfit/gate` can show it.

| Task | Read |
| --- | --- |
| Try Archfit on a first GitHub pull request | [First pull request walkthrough](https://github.com/coupling-dev/archfit/blob/main/docs/user-guide.md#check-pull-requests-on-github) |
| Add a standalone workflow, connect the App, or update the pin | [Configure the workflow](workflow.md) |
| Check pull requests with no App account | [Standalone check](workflow.md#standalone-check) |
| Look up an input or the `id-token` permission | [Inputs](workflow.md#inputs) |
| Find the verdict, read a fork pull request, or diagnose a missing upload | [Read or recover a result](results.md) |
| Require the App check | [App ruleset guide](https://github.com/coupling-dev/archfit-app/blob/main/docs/user-guide.md#configure-the-ruleset) |
| Change or test the Action | [Action architecture](architecture.md) and [contributor instructions](../AGENTS.md) |
