# Changelog

## Unreleased

- fix: release binaries are no longer built with coverage instrumentation; it was meant for e2e test builds only
- feat(chart): optional NetworkPolicy that only admits the Steadybit agent to the extension port (`networkPolicy.create` or `global.networkPolicy.create`, off by default)

## v2.1.46

### Dependency updates

- github.com/cenkalti/backoff/v5 v5.0.3 (removed)
- github.com/klauspost/compress v1.20.5 → v1.21.0
- github.com/steadybit/extension-kit v1.13.4 → v1.13.7
- go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.72.0 → v0.73.0
- go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc v1.47.0 → v1.48.0
- go.opentelemetry.io/proto/otlp v1.11.1 → v1.12.0
- golang.org/x/sys v0.50.0 → v0.51.0
- google.golang.org/genproto/* v0.0.0-20261202194610-22e8acf14972 → v0.0.0-20261208174415-ec42e8b014cb (2 modules)

## v2.1.45

### Dependency updates

- github.com/moby/moby/api v1.57.0 → v1.57.1
- github.com/steadybit/action-kit/go/action_kit_test v1.4.17 → v1.4.19
- github.com/steadybit/discovery-kit/go/discovery_kit_api v1.8.0 → v1.9.0
- golang.org/x/crypto v0.59.0 → v0.60.0
- golang.org/x/net v0.63.0 → v0.64.0
- k8s.io/api v0.37.2 → v0.37.3
- k8s.io/apimachinery v0.37.2 → v0.37.3
- k8s.io/client-go v0.37.2 → v0.37.3
- k8s.io/streaming v0.37.2 → v0.37.3

## v2.1.44

- fix: texts quote values and labels with double quotes instead of single quotes
- fix: sentence case for all user-visible labels, following the [wording guide](https://github.com/steadybit/extension-kit/blob/main/docs/wording.md)

### Dependency updates

- alpine 3.24 → 3.25
- github.com/cenkalti/backoff/v7 v7.0.3 (added)
- github.com/ebitengine/purego v0.10.1 → v0.11.2
- github.com/elastic/go-sysinfo v1.15.5 → v1.16.0
- github.com/getkin/kin-openapi v0.153.0 → v0.154.0
- github.com/grpc-ecosystem/grpc-gateway/v2 v2.31.0 → v2.34.0
- github.com/steadybit/action-kit/go/action_kit_sdk v1.4.3 → v1.4.4
- github.com/steadybit/discovery-kit/go/discovery_kit_sdk v1.6.0 → v1.6.1
- github.com/steadybit/extension-kit v1.13.2 → v1.13.4
- go.opentelemetry.io/auto/sdk v1.2.1 → v1.2.2
- go.opentelemetry.io/otel/* v1.47.0 → v1.48.0 (7 modules)
- go.yaml.in/yaml/v3 v3.0.5 → v3.0.6
- golang.org/x/crypto v0.58.0 → v0.59.0
- golang.org/x/exp v0.0.0-20260908205506-85c1c2202aba → v0.0.0-20261113113407-e3970619a1a4
- golang.org/x/net v0.62.0 → v0.63.0
- golang.org/x/term v0.47.0 → v0.48.0
- google.golang.org/genproto/* v0.0.0-20260928230214-8a89bd6388cc → v0.0.0-20261202194610-22e8acf14972 (2 modules)
- google.golang.org/grpc v1.84.0 → v1.85.0

## v2.1.43

- chore(deps): bump extension-kit to v1.13.1 and discovery-kit SDK to v1.5.1
- chore(deps): update action_kit_sdk to v1.4.3 and discovery_kit_sdk to v1.5.2
- chore(deps): update discovery_kit_sdk to v1.5.3
- chore(deps): update discovery_kit_sdk to v1.6.0
- chore: stop passing the unused token to ghcr-cleanup (#334)
- fix: targets no longer disappear while the extension runs its first discovery after a restart. Until that discovery has finished, the extension tells the agent that it is not ready yet instead of reporting no targets, and the agent keeps the targets it already had. Needs [agent 2.5.1](https://changelog.steadybit.com/#agent-2.5.1) or later.

## v2.1.42

- build(deps): bump github.com/KimMachineGun/automemlimit
- build(deps): bump github.com/moby/moby/api from 1.56.1 to 1.57.0
- build(deps): bump github.com/prometheus/common from 0.73.1 to 0.74.0
- build(deps): bump github.com/sethvargo/go-retry from 0.5.0 to 0.7.0
- build(deps): bump the steadybit group with 2 updates
- chore: remove invalid artifacthub.io/images annotation
- ci: restart test environments without the deployer token (#328)
- ci: stop passing unused secrets to the shared workflow (#327)

## v2.1.41

- build(deps): bump github.com/testcontainers/testcontainers-go
- build(deps): bump the steadybit group with 2 updates
- chore(deps): bump golang.org/x/net to v0.62.0
- fix(chart): raise default memory to 32Mi request / 64Mi limit (#321)
- fix(chart): raise default memory to 32Mi request / 64Mi limit (was 16Mi / 32Mi), to leave room for large query results

## v2.1.40

- build(deps): bump github.com/prometheus/common from 0.72.1 to 0.73.1
- build(deps): bump github.com/steadybit/action-kit/go/action_kit_api/v2

## v2.1.39

- build(deps): bump github.com/KimMachineGun/automemlimit
- build(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- build(deps): bump github.com/steadybit/extension-kit

## v2.1.38

- build(deps): bump github.com/prometheus/common from 0.72.0 to 0.72.1
- build(docker): build with golang:1.27-alpine to pick up Go patch releases

## v2.1.37

- build(deps): bump github.com/sethvargo/go-retry from 0.4.0 to 0.5.0
- build(deps): bump goreleaser/goreleaser from v2.18.2 to v2.18.3

## v2.1.36

- build(deps): bump github.com/moby/moby/api from 1.56.0 to 1.56.1
- build(deps): bump github.com/prometheus/common from 0.71.0 to 0.72.0
- chore(deps): bump golang.org/x/net to v0.61.0
- chore(deps): update go toolchain to 1.27.2

## v2.1.35

- build(deps): bump github.com/steadybit/action-kit/go/action_kit_test

## v2.1.34

- build(deps): bump goreleaser/goreleaser from v2.18.1 to v2.18.2

## v2.1.33

- Add OpenTelemetry tracing support
- Update dependencies

## v2.1.32

- build(deps): bump github.com/moby/moby/api from 1.55.0 to 1.56.0
- build(deps): bump github.com/prometheus/common from 0.70.1 to 0.71.0
- build(deps): bump goreleaser/goreleaser from v2.18.0 to v2.18.1
- chore(deps): bump github.com/KimMachineGun/automemlimit from 0.7.5 to 1.0.0

## v2.1.31

- build(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- build(deps): bump goreleaser/goreleaser from v2.17.1 to v2.18.0

## v2.1.30

- build(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- build(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_test
- build(deps): bump github.com/stretchr/testify from 1.12.0 to 1.12.1

## v2.1.29

- build(deps): bump github.com/moby/go-archive from 0.2.0 to 0.3.0

## v2.1.28

- build(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.0
- build(deps): bump github.com/testcontainers/testcontainers-go
- chore(deps): bump steadybit kits and drop Go patch pin (#293)
- chore(deps): pin goreleaser build toolchain to go1.26.6
- chore(deps): use go-version-file, drop patch pin (go 1.26) (#292)

## v2.1.27

- build(deps): bump goreleaser/goreleaser from v2.17.0 to v2.17.1
- feat: support filtering targets out of discovery

## v2.1.26

- chore(deps): update dependencies

## v2.1.25

- build(deps): bump github.com/prometheus/client_golang
- build(deps): bump github.com/sethvargo/go-retry from 0.3.0 to 0.4.0

## v2.1.24

- ci: skip build on .trivyignore.yml-only changes [skip ci]

## v2.1.23

- build(deps): bump github.com/prometheus/common from 0.69.0 to 0.70.0
- build(deps): bump golang.org/x/crypto from 0.51.0 to 0.52.0
- chore(deps): bump go to 1.26.5 (#284)
- refactor: register extension index via exthttp.RegisterRevisionedHandler (#286)

## v2.1.22

- build(deps): bump github.com/moby/moby/api from 1.54.2 to 1.55.0
- build(deps): bump github.com/prometheus/common from 0.68.1 to 0.69.0
- build(deps): bump github.com/steadybit/action-kit/go/action_kit_sdk
- build(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_sdk
- build(deps): bump github.com/steadybit/extension-kit
- build(deps): bump github.com/testcontainers/testcontainers-go
- build(deps): bump goreleaser/goreleaser from v2.16.0 to v2.17.0
- chore: add Claude Code workflows (#278)
- chore: silence SonarQube finding on secrets: inherit in Claude workflows
- fix: guard non-string PromQL query parameter
- fix: return a clear error instead of panicking when the PromQL `query` parameter is not a string

## v2.1.21

- build(deps): bump alpine from 3.23 to 3.24

## v2.1.20

- build(deps): bump github.com/prometheus/common from 0.67.5 to 0.68.1
- build(deps): bump goreleaser/goreleaser from v2.15.4 to v2.16.0
- chore: update to go 1.26.4
- feat: add weekly auto patch-release workflow

## v2.1.19

- Support discovery group attribute via `STEADYBIT_EXTENSION_DISCOVERY_GROUP` env var (or `discovery.group` Helm value) — when set, the extension adds `steadybit.group=<value>` to every discovered target
- Update dependencies

## v2.1.18

- Bump Go to 1.26.3
- Update dependencies

## v2.1.17

- Bump Go to 1.26.2
- Make the Prometheus request timeout configurable via `STEADYBIT_EXTENSION_REQUEST_TIMEOUT` and raise the default from 5s to 10s.

## v2.1.16

- Bump Go to 1.25.9
- Support if-none-match for the extension list endpoint
- Update dependencies

## v2.1.15

- feat(chart): split image.name into image.registry + image.name
- Support global.priorityClassName
- Update alpine packages in Docker image to address CVEs
- Update dependencies

## v2.1.14

- Update dependencies

## v2.1.13

- Update dependencies

## v2.1.12

- Update dependencies

## v2.1.11

- Update dependencies

## v2.1.10

- add option to retry queries

## v2.1.9

- add option to enable detailed request and response logging
- add option to add additional request parameters to the prometheus query
- update dependencies

## v2.1.8

- fix usage of headerKey and headerValue in the extension

## v2.1.7

- ability to import own certificates for TLS connections to prometheus
- ability to ignore TLS errors for prometheus connections

## v2.1.6

- Updated dependencies
- fixed Prometheus metrics timestamp are wrong in execution run

## v2.1.5

- update dependencies
- fix pkg release

## v2.1.4

- update dependencies
- reduced timeouts for accessing prometheus to 5 seconds

## v2.1.3

- update dependencies
- Use uid instead of name for user statement in Dockerfile

## v2.1.2

- Set new `Technology` property in extension description
- Update dependencies (go 1.23)

## v2.1.1

- add help message to the linux installation configuration

## v2.1.0

- Update dependencies
- add linux package

## v2.0.10

- Update dependencies (go 1.22)

## v2.0.9

- Update dependencies

## v2.0.8

- Update dependencies

## v2.0.7

- Update dependencies

## v2.0.6

- Update dependencies

## v2.0.5

- Added `pprof` endpoints for debugging purposes
- Update dependencies

## v2.0.3

- Possibility to exclude attributes from discovery

## v2.0.2

- update dependencies

## v2.0.2

- migration to new unified steadybit actionIds and targetTypes

## v2.0.1

- update dependencies

## v2.0.0

- Refactoring using `action_kit_sdk`
- Read only file system

## v1.4.0

 - Print build information on extension startup.

## v1.3.0

 - Support creation of a TLS server through the environment variables `STEADYBIT_EXTENSION_TLS_SERVER_CERT` and `STEADYBIT_EXTENSION_TLS_SERVER_KEY`. Both environment variables must refer to files containing the certificate and key in PEM format.
 - Support mutual TLS through the environment variable `STEADYBIT_EXTENSION_TLS_CLIENT_CAS`. The environment must refer to a comma-separated list of files containing allowed clients' CA certificates in PEM format.

## v1.2.0

- Support for the `STEADYBIT_LOG_FORMAT` env variable. When set to `json`, extensions will log JSON lines to stderr.

## v1.1.1

 - Set category to `monitoring` to align with Datadog extension.

## v1.1.0

 - The log level can now be configured through the `STEADYBIT_LOG_LEVEL` environment variable.

## v1.0.1

 - update ActionKit API to fix `executionId` deserialization

## v1.0.0

 - Initial release
