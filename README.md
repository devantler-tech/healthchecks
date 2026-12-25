# healthchecks

Declarative configuration of my [Healthchecks.io](https://healthchecks.io) checks, as
Kubernetes resources that [Crossplane](https://www.crossplane.io/) reconciles with
[`provider-healthchecks`](https://github.com/devantler-tech/provider-healthchecks).

This is one portfolio's monitoring configuration, not a general-purpose Healthchecks
tool. The [platform](https://github.com/devantler-tech/platform) applies every release of
this repository and holds the Healthchecks API key; nothing here is a credential.

## What it declares

| Check | Pinged by | Down means |
| --- | --- | --- |
| `cluster-heartbeat` | the platform's `cluster-heartbeat` CronJob, every five minutes | the production cluster as a whole stopped |
| `alert-publisher` | the platform's `alert-publisher-heartbeat` CronJob, every five minutes while the alert publisher keeps succeeding | platform alerts no longer reach GitHub issues |
| `customer-services` | the platform's `customer-services-heartbeat` CronJob, every five minutes while the website, the portal, the sign-in page and the accounts service all answer | customers cannot use at least one of them, or the job stopped |

A check exists in Healthchecks, and its pinger uses it, only once the platform applies a
release that declares it. Until then the table describes intended monitoring, not current
monitoring.

A check's UUID is also its ping URL, so it is never in this repository. The provider
creates each check and writes its ping URL to a Secret on the cluster, which the pinging
workload reads.

## Render locally

You need Git and `kubectl` with its built-in Kustomize command. No Healthchecks account,
credentials or cluster are needed:

```sh
git clone https://github.com/devantler-tech/healthchecks.git
cd healthchecks
kubectl kustomize deploy
```

Success is a zero exit status and one rendered `Check` for each `check-*.yaml`. The
render does not apply anything or contact Healthchecks.

CI also checks every field against the provider's own schema with
[`crossplane resource validate`](https://docs.crossplane.io/latest/cli/command-reference/), for
the provider release the platform pins. To run that check locally, you need the Crossplane
CLI and network access:

```sh
work="$(mktemp -d)"
kubectl kustomize deploy > "$work/manifests.yaml"
curl -fsSL -o "$work/provider.yaml" https://raw.githubusercontent.com/devantler-tech/platform/main/k8s/bases/infrastructure/crossplane/provider-healthchecks.yaml
crossplane resource validate "$work/provider.yaml" "$work/manifests.yaml" \
  --error-on-missing-schemas --crossplane-image xpkg.crossplane.io/crossplane/crossplane:v2.4.3
```

Expect `0 failure cases`. A misspelled field, a wrong value type, a missing required field
or a kind no schema covers makes the check fail.

## Release and delivery

semantic-release releases a merged change to `main` only when its type releases: `feat`, `fix`,
`perf`, `build(deps)` or a breaking change. Other types, such as `docs`, `chore` or `ci`, merge
without a release, so a change to `deploy/` needs a releasing type to reach the platform. The
release tag publishes `deploy/` as a signed OCI artifact, and the platform applies the newest
stable release.
What is not declared here stays outside Git on purpose: the integrations that notify about a
check, which Healthchecks creates only in its web UI, and the API key.

## License

[Apache-2.0](LICENSE)
