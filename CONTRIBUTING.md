# Contributing

Early-stage repo - the structure is still moving, so open an issue before
starting anything sizeable. Small fixes are welcome without one.

## Ground rules

- Never modify files under your Supabase `docker/` directory. Compose
  overrides and runtime mechanisms only.
- Verify parser behavior against real captured log lines in `vector vrl`
  before claiming it works.
- Every alerting rule needs a unit test in `config/alerting/tests/`: one
  case where it fires and one where it stays quiet. A rule that mirrors an
  Overview panel keeps that panel's threshold.

Working on the pipeline itself and need `vector top`/`vrl`/`tap`? See
[docs/logs/debugging.md](docs/logs/debugging.md).

## Before opening a PR

```bash
bash -n scripts/*.sh
docker exec supabase-observability-vector vector validate \
  --no-environment /etc/vector/base.yaml /etc/vector/backend.yaml
docker run --rm -v "$PWD/config/logs:/cfg:ro" timberio/vector:0.56.0-debian \
  test /cfg/vector.yaml /cfg/tests/db-secrets.yaml
touch jwt
docker run --rm \
  -v "$PWD/config/metrics/otel-collector.yaml:/etc/otel/base.yaml:ro" \
  -v "$PWD/config/metrics/backends/victoriametrics/otel-collector-exporter.yaml:/etc/otel/backend.yaml:ro" \
  -v "$PWD/jwt:/etc/otel/jwt:ro" \
  otel/opentelemetry-collector-contrib:0.153.0 \
  validate --config=/etc/otel/base.yaml --config=/etc/otel/backend.yaml
scripts/check-dashboards.sh
docker run --rm -v "$PWD/config/alerting/rules:/rules:ro" \
  victoriametrics/vmalert:v1.143.0 -dryRun -rule='/rules/*.yaml'
docker run --rm -v "$PWD/config/alerting:/cfg:ro" --entrypoint amtool \
  prom/alertmanager:v0.28.1 check-config /cfg/alertmanager.yaml
docker run --rm -v "$PWD/config/alerting:/cfg:ro" -w /cfg/tests \
  victoriametrics/vmalert-tool:v1.143.0 unittest --files='/cfg/tests/*.yaml'
make verify-logs
```

`touch jwt` keeps Docker from creating a directory at that path when the
file does not exist yet. CI runs the same validate command on every
metrics backend.

The three alerting commands need only Docker: no Supabase and none of this
project's stacks have to be running.

Group commits by feature, not by file.

## License

Contributions are under [Apache 2.0](LICENSE).
