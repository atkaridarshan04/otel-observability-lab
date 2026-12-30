# Learning OpenTelemetry, from scratch, the DevOps way

A hands-on course built around one small application that we deliberately break, observed by a real local stack.

The guiding principle: **nothing is introduced until a problem demands it.** No tool appears in this repo before the phase where you feel its absence.

## The golden path

Everything we build exists to make this five-step drill-down possible:

![Five steps from symptom to cause. An alert says checkout is failing. The dashboard shows which service. An exemplar picks one slow request. Its trace shows the slow step. The log line, found by the same trace_id, says the call to inventory timed out.](docs/img/golden-path.svg)

If a piece of telemetry doesn't help you travel that path, it's cost without value. That is the filter for every decision here.

## The system under observation

<details open>
<summary><b>Request path</b> (animated, click to hide)</summary>

![loadgen calls gateway, which calls orders. After a fraud check, orders calls payments and inventory at the same time. Inventory uses Redis and Postgres. When both calls are back, orders saves the order in Postgres and answers.](docs/img/request-path.svg)

</details>

<details open>
<summary><b>Telemetry path</b> (animated, click to hide)</summary>

![Apps send traces, logs and metrics to otel-agent, which passes them to otel-gateway. The gateway drops noise, hides emails, samples traces and counts requests. Traces go to Tempo, logs to Loki, and Prometheus scrapes metrics from the gateway. Grafana reads all three. Prometheus sends alerts to Alertmanager, which notifies alertsink.](docs/img/telemetry-path.svg)

</details>

Four small Python services, each short enough to read in full, with a topology rich enough to produce every trace shape you'll meet in production: a fan-out, a database, a cache, and a real failure surface. A load generator and (from Phase 5) an alert sink keep them company.

The application code contains **zero OpenTelemetry imports**. That is deliberate, and it is the Phase 0 lesson.

## Getting started

Requires Docker Desktop. The `tools/` scripts need Python 3 (`chaos.py` also needs PyYAML), and Phase 7 needs `kind` and `kubectl`.

```bash
./tools/phase.sh 0       # tear down, check out phase-0 (telemetry OFF), build, start
```

Then see the before-and-after for yourself:

```bash
# 1. The "before" picture: the app works, and nothing is being sent.
docker compose -f lab/docker-compose.yml logs -f otel-collector
curl -s localhost:8080/health

# 2. Flip ONE environment variable. Change no code.
sed -i '' 's/OTEL_ENABLED=false/OTEL_ENABLED=true/' lab/.env
docker compose -f lab/docker-compose.yml up -d --force-recreate

# 3. Read the raw OTLP data model.
docker compose -f lab/docker-compose.yml logs -f otel-collector
```

Step 2 is the entire argument for auto-instrumentation: a service that emitted nothing now emits full distributed traces, metrics and logs, and not one line of `app/` changed. The switch lives in [app/run.sh](app/run.sh) and is controlled from `lab/.env`. It's a DevOps lever, not a developer one.

Now read [docs/00-mental-model.md](docs/00-mental-model.md) and do its exercises.

## The course

| Phase | Adds | Lesson |
|---|---|---|
| 0 | app + one collector → stdout, no UI at all | [The mental model](docs/00-mental-model.md) |
| 1 | + Tempo, Grafana | [Tracing](docs/01-tracing.md) |
| 2 | + Prometheus | [Metrics](docs/02-metrics.md) |
| 3 | + Loki; the correlation triangle closes | [Logs](docs/03-logs.md) |
| 4 | collector → agent + gateway tiers: tail sampling, OTTL, span metrics | [The Collector in depth](docs/04-collector.md) |
| 5 | + Alertmanager, alertsink: SLOs and burn-rate alerts | [Symptom-based alerting](docs/05-alerting.md) |
| 6 | no new services: eight failure scenarios | [Break it on purpose](docs/06-field-guide.md) |
| 7 | + kind cluster, OTel Operator | [Lift to Kubernetes](docs/07-kubernetes.md) |

### Following it in order

`main` is the finished Phase 7 state. Running it while reading Phase 0 spoils the lesson, because Phase 0 is about reading raw OTLP *before* any UI exists.

So each phase has a tag, `phase-0` through `phase-7`, and **every tag is a self-consistent snapshot**: the code, the compose file and the docs all come from that moment. At `phase-0` there is genuinely no Tempo, and `docs/` contains only `00-mental-model.md`.

```bash
./tools/phase.sh 1        # move on to the next phase
./tools/phase.sh main     # back to the finished state
./tools/phase.sh status   # where am I, what's running
```

What the script does for you:

- **Tears down volumes between phases.** Otherwise stale Tempo or Prometheus data from a later phase would show up as history that cannot exist yet.
- **Stashes your `lab/.env` edits.** A chaos knob left on in one phase doesn't leak into the next. Get the edits back with `git stash pop`.
- **Sets `OTEL_ENABLED=false` at `phase-0`.** That makes the before-and-after flip work. The committed value is `true` because the file was captured after the demo had already run.
- **Reinstalls itself after each checkout.** You can run it from any phase, and you never need to return to `main` first.

On a tag you're on a detached HEAD. That's fine for reading and running. To experiment, branch: `git switch -c my-phase-3`.

**To see exactly what a phase changed**, diff the tags. It's often the fastest way to understand a phase:

```bash
git diff phase-2 phase-3 -- lab/ app/     # what did adding logs actually touch?
git diff phase-3 phase-4 -- lab/collector/
git log --oneline phase-0..phase-1
```

## Layout

This shows the directories, plus the files that *are* the point of their directory.

```text
.
├── app/                      # the services: plain business code, no OTel imports
│   ├── run.sh                # the OTEL_ENABLED switch (read this file first)
│   ├── otelkit/              # the internal telemetry helper a platform team ships
│   └── gateway/ orders/ payments/ inventory/ loadgen/ alertsink/
│
├── lab/                      # the Docker Compose stack (Phases 0–6)
│   ├── docker-compose.yml
│   ├── .env                  # the observability switch + chaos knobs
│   ├── collector/
│   │   ├── agent.yaml        # agent tier: per host, cheap work only
│   │   └── gateway.yaml      # gateway tier: tail sampling, PII scrub, span metrics
│   ├── prometheus/rules/     # SLI recording rules + burn-rate alerts
│   ├── prometheus/tests/     # promtool tests for those rules
│   ├── alertmanager/         # routing, grouping, inhibition
│   ├── grafana/              # provisioned datasources + generated dashboards
│   └── tempo/ loki/ postgres/
│
├── k8s/                      # the Kubernetes lift (Phase 7)
│   ├── app.yaml              # the app; note it has NO otel config
│   ├── instrumentation.yaml  # what one annotation turns on
│   ├── collectors.yaml       # agent DaemonSet + gateway Deployment
│   └── rbac.yaml  kind-cluster.yaml  external-backends.yaml
│
├── chaos/scenarios.yaml      # the eight failure scenarios, declaratively
├── tools/                    # phase.sh · chaos · golden_path · waterfall · gen_dashboards
└── docs/                     # one lesson per phase, 00 through 07
```

## Where to look

Everything listens on `127.0.0.1` only, because nothing here has real authentication. `BACKEND_BIND` in `lab/.env` is the one exception, and only Phase 7 needs it. The `phase-0` to `phase-7` tags are older snapshots and publish their ports on every network interface, so run those only on a network you trust.

| | |
|---|---|
| The app | <http://localhost:8080> |
| Grafana | <http://localhost:3000> (anonymous admin, lab only) |
| Prometheus | <http://localhost:9090> · [cardinality](http://localhost:9090/tsdb-status) |
| Tempo API | <http://localhost:3200> |
| Loki API | <http://localhost:3100> |
| Alertmanager | <http://localhost:9093> |
| Alert sink | <http://localhost:8081/alerts> · `docker compose logs -f alertsink` |
| Collector (gateway) | <http://localhost:9464/metrics> app + span metrics · <http://localhost:8889/metrics> self · health <http://localhost:13134> |
| Collector (agent) | <http://localhost:8888/metrics> self · health <http://localhost:13133> |
| zpages | agent <http://localhost:55679/debug/pipelinez> · gateway <http://localhost:55680/debug/pipelinez> |

### Dashboards

There are five. `tools/gen_dashboards.py` generates them instead of anyone hand-writing JSON, because a dashboard clicked together in a browser exists only in one person's history.

| Dashboard | For |
|---|---|
| [RED overview](http://localhost:3000/d/red-overview) | The daily driver: RED per service, business metrics, log volume, live errors |
| [Service detail](http://localhost:3000/d/service-detail) | Templated by `$service`: its RED, its dependencies, its logs |
| [Golden path](http://localhost:3000/d/golden-path) | The drill-down laid out top to bottom: symptom → service → log line |
| [Telemetry pipeline health](http://localhost:3000/d/pipeline-health) | The collector watching itself: refused spans, queue depth, memory |
| [SLO and error budget](http://localhost:3000/d/slo-overview) | Budget remaining, burn rate, and the two-window mechanism drawn |

```bash
python3 tools/gen_dashboards.py
docker compose -f lab/docker-compose.yml restart grafana
```

## Tools

### Break it on purpose

```bash
python3 tools/chaos.py list                    # eight failure scenarios
python3 tools/chaos.py start pool-exhaustion
python3 tools/chaos.py observe                 # symptom → service → trace → log line
python3 tools/chaos.py stop                    # restore healthy defaults
```

`observe` walks the whole golden path in one command. [The field guide](docs/06-field-guide.md) has the real captured output for each scenario, plus a signature table for diagnosing by shape.

**Four of the eight scenarios produce zero errors at the broken service.** If your mental model is "find the service with errors", you will diagnose half of them wrongly.

### Fire a real page

```bash
cd lab
sed -i '' 's/^PAYMENTS_FAILURE_RATE=.*/PAYMENTS_FAILURE_RATE=0.35/' .env
docker compose up -d payments
docker compose logs -f alertsink          # the page arrives within ~2 minutes

# then put it back
sed -i '' 's/^PAYMENTS_FAILURE_RATE=.*/PAYMENTS_FAILURE_RATE=0.0/' .env
docker compose up -d payments             # and watch RESOLVED arrive
```

### Walk the golden path from the terminal

```bash
python3 tools/golden_path.py
```

It picks a recent error log, proves the same `trace_id` resolves in Tempo, and pulls back every log line for that one request across all services. If this works, correlation is wired correctly.

### Read raw OTLP

Everything Tempo shows you can be reconstructed from collector stdout alone. Read it at the **agent**, where data is still unfiltered and unsampled. To do that, add `debug: {verbosity: detailed}` to `exporters:` in `lab/collector/agent.yaml` and to the traces pipeline's `exporters` list, then:

```bash
cd lab
docker compose restart otel-agent
docker compose logs otel-agent --since 2m --no-log-prefix | python3 ../tools/waterfall.py
```

The gateway declares a `debug` exporter but deliberately leaves it out of every pipeline. It's a standing reminder that declaring a component does nothing: only `service.pipelines` activates it.

Do this until it stops feeling like magic. Every later UI is just a faster version of this.

## Run it on Kubernetes

```bash
kind create cluster --config k8s/kind-cluster.yaml
```

The full steps are in [the Phase 7 doc](docs/07-kubernetes.md#setup): opening the backends to the cluster, cert-manager, the OTel Operator, and the manifests in the right order. The headline: `k8s/app.yaml` contains **zero OpenTelemetry configuration**. Each Deployment carries one annotation:

```yaml
instrumentation.opentelemetry.io/inject-python: "true"
```

From that one line, the Operator injects an init container and 18 `OTEL_*` env vars, and puts the SDK on `PYTHONPATH`. These are the same images Compose uses; nothing was rebuilt.

Teardown: `kind delete cluster --name otel-lab`

## Query cheat sheet

Paste these into Grafana's Explore.

**TraceQL**

```traceql
{ .customer.tier = "enterprise" }
{ .order.value_usd > 500.0 }
{ .cache.hit = false }
{ name = "fraud.check" && .fraud.score > 0.9 }
```

**PromQL**

```promql
sum by (job) (rate(http_server_duration_milliseconds_count[1m]))
sum by (job) (rate(http_server_duration_milliseconds_count{http_status_code=~"5.."}[1m]))
histogram_quantile(0.95, sum by (job, le) (rate(http_server_duration_milliseconds_bucket[1m])))
sum by (tier) (rate(orders_placed_total[1m]))
topk(10, count by (__name__)({__name__=~".+"}))          # cardinality offenders

# pipeline integrity: the four numbers that matter
sum by (tier) (rate(otelcol_receiver_refused_spans[1m]))         # data loss NOW
sum(rate(otelcol_exporter_send_failed_spans[1m]))
max(otelcol_exporter_queue_size / otelcol_exporter_queue_capacity)
sum(rate(otelcol_exporter_sent_spans{exporter="otlp/tempo"}[2m]))
  / sum(rate(otelcol_receiver_accepted_spans{tier="gateway"}[2m]))  # sampling keep-rate

# SLO and error budget
slo:checkout_availability:error_ratio5m
slo:checkout_availability:burn_rate1h
slo:checkout_availability:budget_remaining6h
```

**LogQL**

```logql
{service_namespace="shop"} | severity_text="ERROR"
{service_namespace="shop"} | trace_id="<id>"            every line for ONE request
{service_name="orders"} | customer_id="cust-0126"       everything one customer did
sum by (service_name) (rate({service_namespace="shop"}[1m]))
```

## Gotchas

**Bind-mounted config is read once, at startup.** This applies to the collector, Grafana and Prometheus. Editing the file does nothing until the container restarts, and `docker compose up -d` won't recreate a container whose compose definition hasn't changed. The symptom: a new exporter, datasource or dashboard that silently never appears.

```bash
docker compose restart otel-agent otel-gateway   # after collector/*.yaml
docker compose restart grafana                   # after provisioning/ or dashboards/
docker compose restart prometheus                # after prometheus.yml or rules/

# what a collector ACTUALLY loaded:
docker compose logs otel-gateway | grep -oE '"otelcol.component.id": "[^"]+"' | sort -u

# exact component IDs available in this build:
docker run --rm otel/opentelemetry-collector-contrib:0.162.0 components
```

**Prometheus normalises histogram `le` values.** The collector exposes `le="500"`, but Prometheus stores `le="500.0"` — but only for metrics it scrapes, not ones pushed with `remote_write`. A selector copied from `/metrics` matches nothing, *and the rule still reports health "ok"*. Check with `curl -s localhost:9090/api/v1/label/le/values`.

**`sed -i ''` is the macOS form.** On Linux, drop the `''`.

## Useful commands

```bash
cd lab
docker compose ps                          # what's running
docker compose logs -f otel-agent          # telemetry entering the pipeline
docker compose logs -f otel-gateway        # after filtering and tail sampling
docker compose logs -f orders              # one service's app logs
docker compose up -d payments              # apply a changed .env knob (restart won't re-read .env)
docker compose down -v                     # tear down, including volumes

curl -s localhost:8080/health
curl -s localhost:8080/checkout -H 'content-type: application/json' \
  -d '{"customer_id":"cust-0001","sku":"SKU-TELESCOPE","qty":1,"tier":"premium"}' | jq
```
