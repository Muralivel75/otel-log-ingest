# OTel Log Ingestion with De-duplication

A simple log pipeline built on the OpenTelemetry Collector (contrib build):

```
log files ──> filelog receiver ──> parse (time / severity / message)
          ──> logdedup processor ──> batch ──> OTLP/HTTP backend + local JSON file
```

## Files
| File | Purpose |
|---|---|
| `otel-collector-config.yaml` | Collector pipeline (receiver, dedup, exporters) |
| `docker-compose.yml` | Runs the collector in Docker |
| `.env.example` | Backend endpoint, auth header, service name |
| `logs/sample.log` | Sample input with duplicates |

## Run
```bash
cp .env.example .env        # fill in OTLP_ENDPOINT and OTLP_AUTH_HEADER
mkdir -p out && chmod 777 out
docker compose up
```
Put your log files in `./logs/` (or change the volume in `docker-compose.yml`).
The de-duplicated output is also written to `./out/deduped-logs.json`.

## How duplicates are removed
- Each line is parsed as `<RFC3339 timestamp> <LEVEL> <message>`. The timestamp
  becomes the record time and is **not** used for comparison.
- The `logdedup` processor merges records with the same message, severity,
  attributes and resource that arrive within `interval` (10s) into one record
  and adds a `dedup_count` attribute.
- With the sample file, the 4 "User login succeeded" lines become 1 record
  with `dedup_count=4`, and the 2 database timeouts become 1 with `dedup_count=2`.
- Lines that don't match the pattern are kept as-is (`on_error: send`).

Tune it in `otel-collector-config.yaml`:
- Different log format: edit the `regex` in `regex_parser`.
- Wider/narrower dedup window: change `logdedup.interval`.
- Ignore a field when comparing (e.g. a request id): add
  `exclude_fields: [attributes.request_id]` under `logdedup`.

## Sending to a backend
`otlphttp` works with any OTLP-compatible destination. Set `OTLP_ENDPOINT` to
the base URL (the collector appends `/v1/logs`) and `OTLP_AUTH_HEADER` to the
value your backend expects. Remove `debug`/`file` from the exporters list once
you're happy with the output.

Note: `logdedup` is an alpha component in the contrib distribution, so use the
`otel/opentelemetry-collector-contrib` image (not the core image).
