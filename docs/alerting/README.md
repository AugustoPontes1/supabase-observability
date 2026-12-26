# Alerting

vmalert evaluates the alerting rules against the metrics store once a minute
and sends the alerts that fire to Alertmanager, which groups them.

```
metrics store  ◄── query ──  vmalert  ── alerts ──►  Alertmanager
      ▲                         │
      └──── alert state ────────┘
```

Alerting reads only from the metrics store, so the metrics stack has to be
running. See [Start metrics](../README.md#start-metrics). It needs nothing
on Supabase's side.

**No notification is sent yet.** Alertmanager has no destination configured,
so alerts show in its UI and nowhere else. See
[Known limitations](#known-limitations).

## Start

```bash
make up-alerting
```

Without `make`:

```bash
docker network inspect supabase-observability >/dev/null 2>&1 \
  || docker network create supabase-observability
docker compose -f docker-compose.o11y-alerting.yml up -d
```

It starts two containers, both bound to localhost only:

| Container | Port | What it does |
| --- | --- | --- |
| `supabase-observability-vmalert` | `8880` | Evaluates the rules in `config/alerting/rules/` |
| `supabase-observability-alertmanager` | `9093` | Groups the alerts vmalert sends, and holds silences |

## Confirm it works

Give it a minute, then list the rules and their state:

```bash
curl -s http://127.0.0.1:8880/api/v1/rules \
  | jq -r '.data.groups[].rules[] | "\(.name)  \(.state)  \(.health)"'
```

Seven rules, each with health `ok`. A rule whose health is `err` could not
query the metrics store - start the metrics stack and wait for the next
evaluation.

| Page | Shows |
| --- | --- |
| <http://127.0.0.1:8880/vmalert/groups> | Every rule, its state and its last error |
| <http://127.0.0.1:8880/vmalert/alerts> | Alerts that are pending or firing |
| <http://127.0.0.1:9093> | Alerts Alertmanager received, grouped, and where to silence them |

An alert is `pending` from the moment its condition is true, and `firing`
once the condition has stayed true for the rule's `for:` time. Only firing
alerts reach Alertmanager.

To see one fire, stop a service that is scraped and wait five minutes:

```bash
docker stop supabase-imgproxy
# TargetDown is pending after about a minute, and firing after five
docker start supabase-imgproxy
```

## The alerts

Five of the seven follow the **Needs attention** row of the
[Overview dashboard](../dashboards/README.md#what-the-overview-shows) and use
the threshold that turns the matching panel red.

| Alert | Fires when | For | Severity |
| --- | --- | --- | --- |
| `TargetDown` | A scraped service's `up` is `0` | 5m | critical |
| `TargetAbsent` | One of the seven scrape jobs has no `up` series at all | 5m | critical |
| `StorageMetricsAbsent` | No series with `job="storage_api"` is arriving | 10m | warning |
| `ApiServerErrors` | More than 1% of the gateway's responses in the last hour were 5xx, with at least 100 requests in that hour | 5m | critical |
| `ConnectionPressure` | Client connections are above 80% of `max_connections` | 5m | warning |
| `LongOpenTransaction` | The longest open transaction is over 30 seconds old | 5m | warning |
| `InactiveReplicationSlot` | A replication slot has not been active in the last 5 minutes | 10m | warning |

What to look at first:

| Alert | Start here |
| --- | --- |
| `TargetDown`, `TargetAbsent` | [Troubleshooting: a metrics job shows 0 or is missing](../metrics/README.md#troubleshooting-a-metrics-job-shows-0-or-is-missing). `TargetAbsent` for every job at once usually means the collector is down or above its memory limit |
| `StorageMetricsAbsent` | Check that Storage is running and that `overrides/metrics.yml` is registered - see [Enable metrics on Supabase's side](../metrics/README.md#enable-metrics-on-supabases-side) |
| `ApiServerErrors`, `ConnectionPressure`, `LongOpenTransaction`, `InactiveReplicationSlot` | The row for the matching panel in [When a panel turns red](../dashboards/README.md#when-a-panel-turns-red) |

`TargetAbsent` exists because a target does not always report `up = 0` when
something is wrong: while the collector is above its memory limit, the
series have no samples at all. Storage gets its own rule because it pushes
its metrics and has no `up` series. Both are described in
[metrics known limitations](../metrics/known-limitations.md).

## Changing or adding a rule

The rules are in `config/alerting/rules/`, one file per group. vmalert loads
every `.yaml` file in that folder, so a new file needs no change to the
compose file.

Every rule has unit tests in `config/alerting/tests/`. Each test feeds the
rule made-up series and states which alerts must exist at a given time.
After changing a rule, run them - they need only Docker:

```bash
docker run --rm -v "$PWD/config/alerting:/cfg:ro" -w /cfg/tests \
  victoriametrics/vmalert-tool:v1.143.0 unittest --files='/cfg/tests/*.yaml'
```

Then load the change into the running vmalert, without a restart:

```bash
docker kill -s HUP supabase-observability-vmalert
```

If you change a threshold that comes from an Overview panel, change the
panel in `config/dashboards/overview.json` too, so the two keep agreeing.

## Stopping and removing

| Goal | Command |
| --- | --- |
| Stop, keep silences | `make down-alerting` |
| Stop and delete silences | `docker compose -f docker-compose.o11y-alerting.yml down -v` |

vmalert keeps the state of pending and firing alerts in the metrics store,
as the `ALERTS` and `ALERTS_FOR_STATE` series, so a restart does not reset
how long an alert has been pending. Those series follow the metrics store's
retention.

## Known limitations

| Limitation | Where it's from | Status |
| --- | --- | --- |
| No notification is sent. Alerts only show in Alertmanager's UI | `config/alerting/alertmanager.yaml` has one receiver with no destination | Open. A destination such as a webhook or SMTP holds a secret, so it needs a file outside git |
| `ApiServerErrors` never fires when the gateway is Kong | The rule reads Envoy's `envoy_http_downstream_rq_*` metrics, and Kong is not scraped by default | Open |
| `ApiServerErrors` has only been tested with made-up series, not against real 5xx traffic | Unit tests only | Open |
| Nothing alerts when the metrics store or vmalert itself is down | vmalert needs the store to evaluate any rule, and nothing watches vmalert | Open. Rules show health `err` at <http://127.0.0.1:8880/vmalert/groups> while the store is unreachable |
| The Overview's **Auth server errors (1h)** panel has no alert | Not written yet | Open |
| Host and container resources such as disk, CPU and memory are not alerted on | This stack does not collect them | Open |
| Alerts come from metrics only, not from logs | VictoriaLogs and Loki evaluate rules in different ways | Open |
| The store address is fixed to `victoriametrics:8428` in `docker-compose.o11y-alerting.yml`, not chosen by `BACKEND_METRICS` | VictoriaMetrics is the only metrics backend today | Open |
| vmalert's and Alertmanager's pages have no login | Neither has one by default. Both ports are bound to `127.0.0.1` | By design for a single machine. Don't publish the ports without a proxy that adds authentication |
