# Avalanche Helm Chart

Progressive load-testing framework for Snowplow data pipelines.

## Sizing presets

The chart's resource defaults are driven by a top-level `sizingPreset` value. This avoids consumers having to override per-component CPU/memory/replicas/workers just to lift the injector above the smoke-test ceiling.

```yaml
sizingPreset: medium  # small | medium | large
```

| Preset | Injector CPU / mem (limit) | Injector replicas / workers | Intent |
| --- | --- | --- | --- |
| `small` | 500m / 256Mi | 1 / 3 | Smoke tests, kind / docker-desktop. Equivalent to the pre-0.3.0 chart defaults. |
| `medium` (default) | 2000m / 2Gi | 1 / 50 | Sustained multi-k RPS. Designed for ~2000 RPS at the collector, validated with single-injector-pod headroom around 8% CPU at 400 RPS. |
| `large` | 4000m / 4Gi | 1 / 100 | High-throughput perf baselines. Single injector pod with maximum CPU/memory/workers. Multi-replica orchestration is tracked separately — all presets currently pin `injector.replicas` to 1. |

Non-injector components (controller, observer, correlator, adjudicator, aggregator, observerKubernetes, aggregatorKubernetes, nats) scale roughly proportionally across the three presets — see `presets:` in `values.yaml` for the full table. `mockTarget`, `aggregatorKinesisStream` and `aggregatorSignals` are **not** preset-driven — they keep their own `replicas`/`resources` defaults regardless of `sizingPreset`.

### Overriding per component

Per-component `<component>.resources`, `<component>.replicas`, and `injector.config.workers` overrides win over the preset whenever they're set to a non-zero / non-empty value. The override is **all-or-nothing** — if you override `<component>.resources`, you replace the entire preset block, not just one field.

```yaml
# Use the medium preset for everything except injector — pin injector explicitly.
sizingPreset: medium
injector:
  replicas: 5
  config:
    workers: 200
  resources:
    requests: { cpu: "1500m", memory: "1Gi" }
    limits:   { cpu: "3000m", memory: "3Gi" }
```

### Adding a new preset

Add an entry to `presets:` in your values override and point `sizingPreset` at it:

```yaml
sizingPreset: my-custom

presets:
  my-custom:
    injector:
      replicas: 2
      workers: 75
      resources:
        requests: { cpu: "750m", memory: "768Mi" }
        limits:   { cpu: "3000m", memory: "3Gi" }
    # … other components …
```

The chart resolves preset values via the `avalanche.componentResources`, `avalanche.componentReplicas`, and `avalanche.injectorWorkers` helpers in `templates/_helpers.tpl`.

## http injector requests

From 0.16.0 the chart passes `injector.config.headers` and `injector.config.requests` through to the injector config verbatim, for the `http` injector type (avalanche 0.21.0 or later). Without them the injector sends its legacy fixed POST to `endpoint`, and every other injector type renders exactly as before.

```yaml
injector:
  config:
    type: "http"
    endpoint: "http://iglu.example.com"
    headers:
      apikey: "<key>"
    requests:
      - method: GET
        path: /api/schemas/com.acme/click/jsonschema/1-0-0
        weight: 3
      - method: GET
        path: /api/schemas/com.acme/view/jsonschema/1-0-0
        weight: 1
```

Keys, defaults, header precedence and validation are documented in avalanche `docs/HTTP_INJECTOR.md`. The chart does no validation of its own: a bad value fails when the injector starts, with an error naming the key.

## Harness affinity

From 0.19.0, `harnessAffinity` sets a Kubernetes `affinity` on every harness Deployment: nats, injector, all observers, correlator, adjudicator, controller, the aggregators and mockTarget. mockTarget counts as harness because it is a downstream sink (for example, a Snowbridge HTTP target's destination) and loads whichever node it lands on. A non-empty `<component>.affinity` replaces it for that one component; the two are not merged. Only the fluent-bit DaemonSet is left alone, since it must run on every node. With both values unset the chart renders exactly as 0.18.0 did.

Harness pods that land on the system under test's node inflate its measured CPU. To keep them off it, set a pod anti-affinity on its labels:

```yaml
harnessAffinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app.kubernetes.io/name: snowbridge
        namespaces: ["<its namespace>"]   # omit if it shares the release namespace
        topologyKey: kubernetes.io/hostname
```

A `required` rule leaves harness pods `Pending` if the cluster has no other node with room for them; use `preferredDuringSchedulingIgnoredDuringExecution` where that matters more than a clean measurement.

## Binary healthcheck

From 0.23.0, the top-level `binaryHealthcheck` (default `true`) makes every component's liveness and readiness exec probe run `/opt/snowplow/avalanche healthcheck --url http://<release>-nats:8222/healthz` instead of `/bin/sh -c "wget -q --spider ..."`. The check is the same, a GET to the NATS monitor endpoint, but the images no longer need a shell or busybox, so they can run on a distroless base. The controller and mock-target keep their `httpGet` probes, which never needed a shell.

The `healthcheck` subcommand ships in avalanche 0.37.0. With older images, set `binaryHealthcheck: false` and every component, the observer included, uses the shell probe. That matches 0.19.x, or 0.20.0–0.21.1 with `observer.binaryHealthcheck: false`. On 0.20.0–0.21.1 defaults the observer used the binary probe, so to keep that, also set `observer.binaryHealthcheck: true`. A component's own `binaryHealthcheck` (for example `observer.binaryHealthcheck`, which 0.20.0 added for the observer alone) overrides the top-level value for that component when set. Leave it unset to follow the top-level value: an observer set to `false` keeps the shell probe and never goes Ready on a distroless image.

**Upgrading from 0.20.0–0.22.0 with images older than 0.37.0:** if you set only `observer.binaryHealthcheck: false` to keep old images working, that no longer covers the other components. On 0.23.0 they default to the binary probe, fail liveness and restart in a loop. Set the top-level `binaryHealthcheck: false` instead, or move the images to 0.37.0 or later in the same change.

The same applies to a release first installed from 0.19.x or earlier and upgraded with `helm upgrade --reuse-values`: the reused values have no `binaryHealthcheck` key, and a missing key counts as `true`. With images older than 0.37.0, pass `--set binaryHealthcheck=false` on that upgrade.

From 0.25.1, `binaryHealthcheck` (top-level or per component) also accepts the strings `"true"` and `"false"`, in any case, as passed by `--set-string` or a Terraform `helm_release` `set` block. Before 0.25.1 the string `"false"` counted as true, so the component silently kept the binary probe. Any other value fails the render.

A mutable image tag (`latest`, `kubernetes`) under `imagePullPolicy: IfNotPresent` can run a node's cached copy, which may predate 0.37.0 and lack the `healthcheck` subcommand. Pin a version tag, or set `imagePullPolicy: Always`, when moving to the binary probe.

### Debugging a distroless pod

A distroless image has no shell, so `kubectl exec -it <pod> -- sh` fails. Attach an ephemeral debug container that shares the component's process namespace instead:

```bash
kubectl debug -it <pod> --image=busybox --target=<container>
```

`--target` names the avalanche container (for example `observer`), so `ps` and `/proc/1/root` show the component's processes and filesystem.

## Disruption protection

From 0.21.0, two values keep a run's pods on their nodes while the cluster scales in or rebalances. Both default to off, and with both off the chart renders exactly as 0.20.0 did.

`harnessDisruptionProtection.enabled: true` covers every harness Deployment, the same set `harnessAffinity` covers. Each pod gets the annotation `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` and the label `avalanche.snowplow.io/disruption-protected: "true"`, and one PodDisruptionBudget, `<fullname>-harness`, selects that label within the release with `maxUnavailable: 0`. The fluent-bit DaemonSet is not covered.

`systemUnderTestDisruptionBudget` renders a second PodDisruptionBudget, `<fullname>-sut`, for the system under test. That runs in the same namespace but is deployed outside this chart, so the caller passes its pod selector:

```yaml
systemUnderTestDisruptionBudget:
  enabled: true
  matchLabels:
    app: sp-snowbridge-<env name>   # the system under test's Deployment selector
```

An empty selector would match every pod in the namespace, so the chart fails to render if `enabled` is true and `matchLabels` is empty. Don't point it at pods another PodDisruptionBudget already selects: a pod matched by two cannot be evicted at all.

What this protects against:

- **cluster-autoscaler scale-in** is blocked: it won't pick a node holding an annotated pod, or drain one a budget forbids.
- **A managed node group drain**, such as an ASG AZRebalance, waits for the budget only until its own timeout, then terminates the node anyway. The protection narrows that window; it doesn't close it.

## Metrics Service for the system under test

From 0.26.0, `systemUnderTestMetricsService` renders a ClusterIP Service, `<fullname>-sut-metrics`, in front of the system under test's metrics endpoint. Use it when the system under test is deployed outside this chart without a Service for that port, so the `prometheus-jvm` observer has an address to scrape. Enrich on DS4 `aws_rt_pipeline` is the case it was added for: Enrich serves `/metrics` on its health port, 8000, but the stack creates a Service only for HTTP input. Off by default, and when off the chart renders as 0.25.1 did.

```yaml
systemUnderTestMetricsService:
  enabled: true
  matchLabels:
    app: sp-enrich-<env name>   # the system under test's Deployment selector
  port: 8000                    # Service port and targetPort
```

Point the observer at it:

```yaml
observerPrometheus:
  enabled: true
  config:
    targets:
      - url: "http://<fullname>-sut-metrics.<namespace>.svc.cluster.local:8000/metrics"
        role: "enrich"
```

The selector is `matchLabels` alone, without the release labels, since the pods aren't part of the release. A Service selects pods only in its own namespace, so the system under test must run in the release's namespace; otherwise the Service has no endpoints and the observer scrapes nothing. An empty selector would match every pod in the namespace, so the chart fails to render if `enabled` is true and `matchLabels` is empty.

## Bad-path runs

From 0.22.0 the chart renders three keys for bad-path load tests:

- `injector.config.generator.schemaViolationRatio` → `schema_violation_ratio`: the share of events, in [0, 1], made to fail Enrich schema validation so they land on the bad stream. Needs avalanche 0.38.0. Unset or `0` renders nothing.
- `observer.config.source` → `source`: the sink the observed stream is (`enriched`, `bad`). Needs avalanche 0.36.0.
- `observer.config.badRowTypes` → `bad_row_types`: the bad-row types a `snowplow-bad-kinesis` observer correlates. Needs avalanche 0.39.0.

To observe the bad stream, set `observer.config.type: snowplow-bad-kinesis` and point `streamArn` at Enrich's bad stream. Its `source` defaults to `bad`, so it needs neither of the other observer keys. With none of these set, the chart renders exactly as 0.21.1 did.

### Both sinks at once

From 0.25.0, `observerBad` deploys a second stream observer, so one run can observe Enrich's enriched and bad streams together (a 90/10 good/bad mix, say). Keep `observer` on the enriched stream with `source: enriched`, and point `observerBad` at the bad stream:

```yaml
injector:
  config:
    generator:
      schemaViolationRatio: 0.1
observer:
  config:
    type: snowplow-enriched-kinesis
    streamArn: arn:aws:kinesis:eu-central-1:123456789012:stream/enriched
    source: enriched
observerBad:
  enabled: true
  config:
    streamArn: arn:aws:kinesis:eu-central-1:123456789012:stream/bad
```

It renders its own Deployment (`<release>-observer-bad`, component label `monitoring-bad`), pod config `observer-bad.yaml` and controller stub `external-observer-bad.yaml`. Image, resources, affinity and `binaryHealthcheck` follow `observer` unless set. Replicas default to the sizing preset's observer count, not `observer.replicas`, so sharding the enriched observer doesn't change the bad one. Its `componentId` and `config.name` must be equal to each other and differ from the observer's; the render fails otherwise. The test plan must:

- list `/configs/external-observer-bad.yaml` under `components.observers`, next to `/configs/external-observer.yaml`;
- set `observer_replicas_by_source` (e.g. `{enriched: 1, bad: 1}`), so the controller numbers each sink's observers separately. Without it the two observers split one numbering and each reads only part of its stream.

Needs avalanche 0.41.0. `observerBad` is not rendered when `mockTarget.enabled`. Left disabled, the chart renders exactly as 0.24.0 did.

## NATS image

From 0.24.0 NATS runs `nats:2.15` (nats-server 2.15.3), pinned by its multi-arch index digest, instead of `nats:2.10-alpine`. On 2026-11-30 `docker scout cves` found 16 Critical and 68 High in `nats:2.10-alpine`, mostly from its Go build rather than the Alpine base, and none in `nats:2.15` on amd64 or arm64.

`nats:2.15` is built `FROM scratch`, so it has no shell. Its liveness and readiness probes are `httpGet /healthz` on the monitoring port, and the server args (`--js`, `-m <monitoringPort>`) are unchanged, so nothing else in the chart changes. The digest is part of `nats.image.tag` (`2.15@sha256:…`), so overriding the tag replaces the version and the pin together: set `tag: "2.15"` to pull by tag alone, or a new `<version>@sha256:<digest>` to pin another image.

## Fluent Bit image

From 0.27.0 the optional Fluent Bit DaemonSet (`logging.fluentbit.enabled`, off by default; snowman turns it on in `kubernetes-local` mode) runs a `fluent/fluent-bit` 5.2 image, pinned by its multi-arch index digest, instead of `fluent/fluent-bit:3.0`. On 2026-11-30 `docker scout cves` found 7 Critical and 111 High in `3.0`.

From 0.28.0 it runs `5.2.2`. On 2026-12-16 `5.2.2` showed 0 Critical and 3 High on amd64 and arm64, against 0 Critical and 8 High for the `5.2.1` that 0.27.0 pinned. 5.2.2 fixes the openssl and glibc Highs. The 3 that remain are in krb5 `1.21.3-5+deb13u2` (CVE-2026-144714, CVE-2026-137717, CVE-2026-144713), which Debian 13 hasn't fixed yet, so no published Fluent Bit image clears them.

The image config is unchanged from 3.0 (runs as root, same entrypoint, config read from `/fluent-bit/etc/fluent-bit.conf`), and 5.2 still supports the classic config format, so the ConfigMap and DaemonSet don't change. 5.2.2's new connection, HTTP and OAuth2 defaults apply to network inputs, which the chart's tail → kubernetes → loki pipeline doesn't use. As with NATS, the digest is part of `logging.fluentbit.image.tag` (`5.2.2@sha256:…`), so overriding the tag replaces the version and the pin together.

## Background

The pre-0.3.0 chart shipped a single set of resource defaults sized for demos, not for load generation. At 500 RPS the injector OOMKilled, took a heartbeat-miss restart, then fell off the NATS rate update. Consumers (snowman sandbox path, DS4 collector tests) carried per-field overrides in their own values.yaml templates to work around this. Presets centralise the sizing decision in the chart so consumers can pick a preset and stop carrying overrides — see ticket QA-780 for the full design and the calibration data behind these numbers.
