# Contributing

This repository holds one portfolio's Healthchecks.io configuration. Discuss a change in
an [issue](https://github.com/devantler-tech/healthchecks/issues) first.

Never put a check's UUID, a ping URL or an API key in an issue, a pull request or a
file: each one lets anyone ping or change the checks. Report a security problem through
this repository's private
[Report a vulnerability](https://github.com/devantler-tech/healthchecks/security/advisories/new)
form.

To change a check, edit its file in `deploy/`, render with `kubectl kustomize deploy`, and
open a pull request with a Conventional Commit title. CI validates every field against
the provider's schema; see [README.md](README.md#render-locally) to run that check locally.
