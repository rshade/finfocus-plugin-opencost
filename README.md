# FinFocus OpenCost plugin

![FinFocus](assets/finfocus-logo-horizontal-light.svg#gh-light-mode-only)
![FinFocus](assets/finfocus-logo-horizontal-dark.svg#gh-dark-mode-only)

[![Test](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/test.yml)
[![Kind](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/kind.yml/badge.svg?branch=main)](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/kind.yml)
[![Release Please](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/release-please.yml/badge.svg?branch=main)](https://github.com/rshade/finfocus-plugin-opencost/actions/workflows/release-please.yml)

`finfocus-plugin-opencost` is a FinFocus cost source named `opencost`.
It reads Kubernetes allocation costs over HTTP and serves them with gRPC.
The protocol is `finfocus-spec` v0.7.12.

This plugin integrates [OpenCost](https://opencost.io/)
([source on GitHub](https://github.com/opencost/opencost)) and
[Kubecost](https://www.apptio.com/products/kubecost/) and is a plugin for
[FinFocus](https://finfocus.dev/), the Pulumi cost CLI.
See the [FinFocus docs page for this plugin](https://finfocus.dev/docs/plugins/opencost/).

## Capabilities

`GetPluginInfo` reports the capabilities the configured profile can serve.
Profile `opencost` (the default) reports:

- `PROJECTED_COSTS`
- `ACTUAL_COSTS`
- `PRICING_SPEC`
- `ESTIMATE_COST`
- `BATCH_COST`
- `DRY_RUN`

Profile `kubecost` reports the same six and adds `BUDGETS`.
With `recommendations` on, profile `opencost` also reports `RECOMMENDATIONS`.
`plugin.manifest.json` lists all eight, because it describes what the binary can serve across configurations.

`DryRun` answers `finfocus plugin inspect opencost <type>` without calling the allocation backend.
For a supported type it maps every FOCUS field that `GetActualCost` can fill.
`billing_currency` is supported.
`charge_period_start`, `charge_period_end`, `tags`, and `extended_columns` are conditional, and each names its condition.
Every other field is unsupported, including `billed_cost`: the actual cost amount is `ActualCostResult.cost`, not a FOCUS column.
An unsupported type returns `resource_type_supported=false` with no mappings and no error.
`configuration_valid` repeats the config validation the binary runs at start-up.

The provider list is `kubernetes`.
The plugin does not report `ALLOCATION` and does not implement `AllocatorService`.
Profile `kubecost` `GetBudgets` calls `GET /model/budgets` and returns rules whose `values.namespace` is set.
A request tag `namespace` keeps that namespace.
`amount.currency` comes from pricing config.
When `include_status` is set, spend over the limit is exceeded, spend equal to the limit is critical, and spend that reaches the lowest action percentage is warning.
Spend under that percentage is healthy.
The summary counts OK, warning, critical, and exceeded for the budgets the filter returns.
Those four counts equal the number of budgets.
Critical stays its own count.
A request without `include_status` omits the summary.
A rule with an unsupported interval or no spend limit is skipped with one WARN per rule; the rest are returned.
The first returned budget carries `skippedRules` and `skippedRuleReasons` in metadata.
A namespace filter that removes every returned budget also removes that metadata; the WARN log still names each skipped rule.
That response is a contract fixture and is not verified against live Kubecost.
That decision is in [docs/allocator-decision.md](docs/allocator-decision.md).
The plugin leaves the FOCUS split-cost columns (`allocated_*`) empty; [docs/focus-split-cost.md](docs/focus-split-cost.md) explains why.

## Installation

```bash
make build
make install
```

`make build` writes `bin/finfocus-plugin-opencost`.
`make install` builds the binary and copies it to `~/.finfocus/plugins/opencost/v<version>/`, or under `$FINFOCUS_HOME` when that is set.
The version comes from `.release-please-manifest.json` unless `VERSION` is set, for example `make install VERSION=0.1.2`.
It also writes `plugin.manifest.json` with `version` set to `v<version>`.
`finfocus plugin validate` requires the manifest version to equal the version directory name.
Release archives carry a manifest stamped the same way, so a registry install into `v0.1.2/` validates.

## Configuration reference

The process reads the file in `OPENCOST_CONFIG`.
When `OPENCOST_CONFIG` is empty, it reads `KUBECOST_CONFIG`.
A missing file leaves the environment values in place, even when the path is a typo.

Precedence runs defaults first, then the environment, then the file for the keys it sets.
`OPENCOST_PROFILE`, `OPENCOST_CURRENCY`, `OPENCOST_INCLUDE_USAGE`, `OPENCOST_RECOMMENDATIONS`, `OPENCOST_RECOMMENDATION_HEADROOM`, and `KUBECOST_API_TOKEN` are read again after the file and win when set.

Startup stops with an error that names the file or the variable when the file does not parse, `KUBECOST_TIMEOUT` is not a duration, `OPENCOST_RECOMMENDATION_HEADROOM` is not a number, or `KUBECOST_TLS_SKIP_VERIFY`, `KUBECOST_ALLOW_INSECURE_HTTP`, `OPENCOST_INCLUDE_USAGE`, or `OPENCOST_RECOMMENDATIONS` is set to anything other than `true` or `false`.
Before serving, the plugin validates the config: without a `kube` block, `baseUrl` must be an `https` URL with a host, or an `http` URL on `localhost`, `127.0.0.0/8`, or `::1`, unless `allowInsecureHttp` is set. `profile` must be empty, `opencost`, or `kubecost`. A set `currency` must be three upper-case letters. `recommendations` needs `recommendationHeadroom` above zero and profile `opencost`. `timeout`, `requestsPerSecond`, and `rateBurst` must not be negative. A set `caCertFile` must be a PEM file the process can read. A set `kube.service` replaces `baseUrl`, so `baseUrl`, `tlsSkipVerify`, `caCertFile`, and `allowInsecureHttp` next to it are errors, `profile` must not be `kubecost`, and `kube.port` must be 1 to 65535.
A failure exits with a one-line reason.
No error or log line contains the API token.

Each log line is JSON from the SDK's plugin logger (`pluginsdk.NewPluginLogger`).
It carries `plugin_name` `opencost` and `plugin_version`; `finfocus logs` reads `plugin_name` to name the source.

The API token is `KUBECOST_API_TOKEN` only.
A YAML `apiToken` field is ignored.
Request logs do not include the token.

`config.example.yaml` contains every YAML key from the client config.

| Key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `baseUrl` | `KUBECOST_BASE_URL` | empty | Origin of the allocation API. A query needs this value. |
| `profile` | `OPENCOST_PROFILE` | `opencost` | `opencost` or `kubecost`. The environment variable wins. |
| `currency` | `OPENCOST_CURRENCY` | empty | ISO 4217 code used when the body does not name one currency. The environment variable wins. The plugin does not assume USD. |
| `defaultWindow` | `KUBECOST_DEFAULT_WINDOW` | `30d` | Stored on the client. Cost methods send their own window. |
| `timeout` | `KUBECOST_TIMEOUT` | `15s` | HTTP client timeout. |
| `tlsSkipVerify` | `KUBECOST_TLS_SKIP_VERIFY` | `false` | Set the variable to `true` to skip certificate checks. Startup then logs one warning. Leave it unset on a shared cluster. |
| `allowInsecureHttp` | `KUBECOST_ALLOW_INSECURE_HTTP` | `false` | Allow an `http` base URL whose host is not loopback. `http://localhost` works with this left `false`. |
| `caCertFile` | `KUBECOST_CA_CERT_FILE` | empty | PEM bundle added to the system trust pool. A missing or unparsable file stops startup. |
| `kube` | none | empty | Reach OpenCost through the Kubernetes API server service proxy. A set `kube.service` turns it on and excludes `baseUrl`. Keys below. |
| `kube.context` | `OPENCOST_KUBE_CONTEXT` | current context | Kubeconfig context. An unknown context stops startup. |
| `kube.namespace` | `OPENCOST_KUBE_NAMESPACE` | `opencost` | Namespace of the OpenCost service. |
| `kube.service` | `OPENCOST_KUBE_SERVICE` | empty | OpenCost service name. Needs `get` on `services/proxy`. |
| `kube.port` | `OPENCOST_KUBE_PORT` | `9003` | Service port. |
| `kube.kubeconfig` | none | `KUBECONFIG`, then the default path | Kubeconfig file. With none present, a pod's service account is used. |
| `cacheTTL` | none | `30s` | How long a successful allocation URL is reused. `0s` selects 30 seconds. A negative value disables the cache. |
| `requestsPerSecond` | none | `10` | Outbound allocation rate. `0` selects 10 per second. Past that limit, the call is `ResourceExhausted` and does not reach the backend. |
| `rateBurst` | none | `20` | How many outbound requests may run together. `0` selects 20. |
| `includeUsage` | `OPENCOST_INCLUDE_USAGE` | `false` | Add efficiency and request/usage extended columns to actual cost results (see API notes). A set variable wins over the file. |
| `recommendations` | `OPENCOST_RECOMMENDATIONS` | `false` | Turn on right-sizing `GetRecommendations` and report `RECOMMENDATIONS`. Profile `opencost` only. Needs `recommendationHeadroom`. |
| `recommendationHeadroom` | `OPENCOST_RECOMMENDATION_HEADROOM` | none | Fraction above average usage that a recommended request keeps, for example `0.2` for 20%. Required when `recommendations` is on; there is no default. |
| `clusterId` | `KUBECOST_CLUSTER_ID` | empty | Profile `kubecost` `EstimateCost` sends this as `clusterID`. Other cost methods do not. |
| `defaultNamespace` | `KUBECOST_DEFAULT_NAMESPACE` | `default` | Profile `kubecost` `EstimateCost` sends this as `defaultNamespace`. Other cost methods do not. |
| `predictionWindow` | `KUBECOST_PREDICTION_WINDOW` | `2d` | Profile `kubecost` `EstimateCost` sends this as `windowAvgUsage`. Other cost methods do not. |

## Security

gRPC authentication is a non-goal. FinFocus starts this plugin and dials it on `127.0.0.1`.

A non-loopback `http` base URL stops startup unless `allowInsecureHttp` is set.
`http://localhost` and other loopback hosts still start.
When `tlsSkipVerify` is on, startup logs one warning and the line does not include the API token.
`caCertFile` trusts a private CA without turning verification off.

## Profiles

An empty `profile` selects `opencost`.
Any other value than `opencost` or `kubecost` returns `unknown allocation profile`.

### Profile `opencost`

The client calls `GET /allocation` with `includeIdle=false` and `shareIdle=false`.
It does not send a bearer token.

### Profile `kubecost`

> **Experimental.** Profile `kubecost` is verified only against contract fixtures, not a live backend.
> `GetPluginInfo` metadata says `kubecost_profile=experimental` and `kubecost_verified=false`, each budget carries `verified=false`, and start-up logs one warning.
> The decision and what would lift it are in [docs/kubecost-kind-spike.md](docs/kubecost-kind-spike.md).

The `kubecost` profile calls `GET /model/allocation` with `idle=false`, `accumulate=false`, and `shareIdle=false`.
It sends `Authorization: Bearer` when `KUBECOST_API_TOKEN` is set.
An empty token sends no `Authorization` header.

Both profiles probe `GET /healthz` on `baseUrl`.
A status below 400 is healthy.
A status of 400 or higher is an error that includes the status code.
The probe skips the allocation cache and the rate limit.
The plugin process stays on gRPC and does not serve HTTP `/healthz` itself.

Filter values that contain a quote, plus sign, backslash, whitespace, or parenthesis are `InvalidArgument`.
The client does not send those values.

## Resource identifiers

`GetActualCost` accepts these resource ids:

- `namespace/<name>`
- `controller/<namespace>/<name>`
- `pod/<namespace>/<name>`
- `node/<name>`

When the request sets `resource`, that descriptor selects the object. `metadata.name` and `metadata.namespace` in attributes replace the same tag keys. An unset `resource` keeps the resource id and tag path. A missing row names the descriptor id.

`Supports` accepts these types:

- `kubernetes:core/v1:Namespace` and `k8s-namespace`
- `kubernetes:core/v1:Pod` and `k8s-pod`
- `kubernetes:core/v1:Node` and `k8s-node`
- `kubernetes:apps/v1:Deployment`
- `kubernetes:apps/v1:StatefulSet`
- `kubernetes:apps/v1:DaemonSet`
- `kubernetes:apps/v1:ReplicaSet`
- `kubernetes:batch/v1:Job`
- `kubernetes:batch/v1:CronJob`
- `k8s-controller`

`kubernetes:core/v1:Service` is unsupported.
`Supports` returns false with a reason.
A direct `ec2` request is `InvalidArgument` on projected cost and pricing.

For projected cost and pricing, the descriptor id is the name of a namespace or a node.
A pod or controller id is `namespace/name`.
How core copies Pulumi types is recorded in [docs/resource-mapping.md](docs/resource-mapping.md).

## API notes

`GetActualCost` returns `totalCost` for matching rows, including a real zero.
No matching row is the SDK no-data response: no results and `FALLBACK_HINT_RECOMMENDED`.
The RPC succeeds and returns no gRPC error.
`finfocus cost actual` still lists that resource under ERRORS as `plugin call failed: no cost data available`, which is the host's own message for an empty result.
Labels from the row are focus tags.
The controller kind is extended column `controllerKind`.
Annotations are extended columns `annotation.<key>`.
With `includeUsage` on, each actual result also carries the row's efficiency and request/usage averages: `efficiency.cpu`, `efficiency.ram`, `efficiency.total`, `request.cpu_cores`, `usage.cpu_cores`, `request.ram_bytes`, and `usage.ram_bytes`, plus `efficiency.gpu` when the row has a GPU.
Values are the shortest exact decimal of the recorded number. The `__idle__` row has none of them, and the cost does not change.
The field names are verified against OpenCost recordings only; profile `kubecost` reads them when present, unverified.
The query window is the window on the request.
Each result's `focus_record.charge_period_start` and `charge_period_end` are the row's `start` and `end`: the part of the window that row has data for.

When the rows start later or end earlier than the window, the plugin asks for the cluster-wide span over the same window (aggregate `cluster`).
If that span is also short, the backend has no data for part of the window, for example because Prometheus retention is shorter than the window.
The plugin then logs a `warn` event `allocation data covers only part of the requested window` with `window_start`, `window_end`, `data_start`, `data_end`, and `coverage` (the covered fraction).
The cost stays the backend's `totalCost`; it is not extrapolated.
An object created inside a fully retained window does not log the warning.
A window that ends after the query is measured to the query time.
Uncovered time up to one hour, or up to one percent of the window when that is longer, is step alignment or collection lag and does not count.
The actual `BatchCost` path takes the cluster-wide span from its own unfiltered query.
FinFocus core writes plugin stderr to its log file, so `finfocus logs` shows the warning under source `opencost` (`finfocus logs --source opencost`).
The `cost actual` table does not show it yet, and core does not read the charge period for this (a core follow-up).

`GetProjectedCost` queries window `30d`.
Monthly cost is `totalCost / (minutes / 60) * 730`.
`unit_price` is the observed hourly rate.
`billing_detail` states that this is a 30-day trailing average projected to a 730-hour month.
A namespace row's `billing_detail` adds that the figure includes every workload in the namespace.
Pricing a `Namespace` and its workloads in one stack therefore counts the workloads twice, because FinFocus sums every row.

`GetPricingSpec` uses that same 30-day query.
`provider` is `kubernetes`.
`billing_mode` is `per_hour`.
`unit` is `hour`.
`source` is `opencost`.
`rate_per_unit` is the observed hourly rate.
A zero rate is only a real zero total.

On profile `opencost`, `EstimateCost` reads `metadata.name` for a namespace and queries window `30d` on the allocation API.
On profile `kubecost`, `EstimateCost` posts the resource attributes to `POST /model/prediction/speccost`.
`cost_monthly` is `costAfter.totalMonthlyRate` from that response.
The fixture follows `kubectl-cost` `pkg/query/prediction_speccost.go` at commit `1f45d3085b2ffa84758bfa8131ea8b7784cd8ed1`.
It is not verified against live Kubecost.

`GetRecommendations` is off unless `recommendations` is set, and then it needs `recommendationHeadroom`; there is no default headroom.
It works on profile `opencost` only.
It queries window `30d` by namespace and controller and returns one `ADJUST_REQUESTS` recommendation for each controller whose CPU or memory request average is above usage × (1 + headroom).
The recommended request is that target rounded up to 1m CPU or 1Mi memory, and never below one unit, because a zero request changes the pod's QoS class.
Requests are totals across the controller's pods.
The saving uses the same row's observed rates (`cpuCost / cpuCoreHours`, `ramCost / ramByteHours`) over 24, 730, or 8760 hours for `daily`, `monthly` (default), or `annual`.
It is an estimate: OpenCost bills the larger of request and usage, so the saving assumes the new request is what gets billed.
The id is `opencost/rightsize/<namespace>/<controller>`.
`excluded_recommendation_ids`, `filter`, `target_resources` (controllers only), and paging apply; results sort by saving, largest first.
There is no `DismissRecommendation` or `GetRecommendationHistory`, because both need stored state.

`BatchCost` issues one allocation query and returns results in request order.
For an estimate or projected batch, a missing object is a per-item `NotFound`, including when currency is unset.
For an actual batch, a missing object is per-item actual cost data with no results and `FALLBACK_HINT_RECOMMENDED`.
A present row with no currency is a per-item `FailedPrecondition`.

Currency comes from the allocation body when that body names one currency.
Otherwise it comes from `currency` or `OPENCOST_CURRENCY`.
When both are empty, the RPC is `FailedPrecondition` and the message is `currency is not set in the allocation response or pricing config`.

## Deployment

A `kubectl port-forward` with `baseUrl` is a development path. For a CI runner, a workstation, or a pod, set `kube.service` and the plugin reaches OpenCost through the Kubernetes API server with your kubeconfig. See [docs/production.md](docs/production.md) for the RBAC grant and each setup.

Build the binary and install it for a local FinFocus host:

```bash
make build
make install
```

Build a container from the source tree.
The image runs the static binary as `nonroot`.

```bash
docker build -t finfocus-plugin-opencost:dev .
docker run --rm finfocus-plugin-opencost:dev --help
```

`--help` prints `-version`, `-version-full`, and `-port`, and the process exits 0.
`-port` overrides `FINFOCUS_PLUGIN_PORT`.

The project kind suite is `make e2e-kind`.
`make e2e-kind-up` deletes a cluster named `oc-e2e` and then creates it.

[examples/kubernetes](examples/kubernetes/README.md) is a Pulumi stack for a namespace, a deployment, a service, and a `DaemonSet`.
`pulumi preview` renders manifests and does not need a cluster.
FinFocus can price the checked-in plan:

```bash
finfocus cost projected --pulumi-json examples/kubernetes/preview.json
finfocus cost actual --pulumi-json examples/kubernetes/preview.json \
  --from 2026-09-01 --to 2026-10-03
```

The service in that plan stays unsupported.

## Troubleshooting

- Message `currency is not set in the allocation response or pricing config`: set `currency` or `OPENCOST_CURRENCY`. Recorded OpenCost bodies omit currency.
- Message `unknown allocation profile`: set `profile` to `opencost` or `kubecost`.
- Message `allocation request rate limit exceeded`: the RPC is `ResourceExhausted`. Raise `requestsPerSecond` or `rateBurst`. That call did not reach the API.
- Certificate errors on a local server: set `KUBECOST_TLS_SKIP_VERIFY` to `true`. Leave verification on for a shared cluster.
- The `kubecost` profile returns status 401: the RPC is `Unauthenticated`. Set `KUBECOST_API_TOKEN`. The `opencost` profile does not send that token.
- The backend returns status 403: the RPC is `PermissionDenied`. The token in `KUBECOST_API_TOKEN` lacks the permission the endpoint needs.
- `Supports` names `kubernetes:core/v1:Service`: this plugin has no allocation filter for a Service.
- Message `no cost data available for resource`: the 30-day window has no matching row. `GetProjectedCost`, `GetPricingSpec`, and `EstimateCost` map that to `NotFound`, because an OK response on those RPCs is a price. `GetActualCost` returns no results with `FALLBACK_HINT_RECOMMENDED` instead.
- The API returns HTTP 400 as plain text. A rejected window starts with `Invalid 'window' parameter`.
- Health fails while a cached cost call succeeds: `Check` calls `GET /healthz` and does not read the allocation cache.
- `docker run --help` exits 0. The usage text is on stderr and includes `-version` and `-port`.

## Testing

```bash
make test
```

`make e2e-kind` compares `GetActualCost` for namespace `oc-test` with `testdata/opencost-real/expected.json`.
Tests do not rewrite that directory.

## License

Apache-2.0. See [LICENSE](LICENSE).
