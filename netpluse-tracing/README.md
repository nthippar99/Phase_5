# NetPulse Monitoring and Tracing

NetPulse is a FastAPI service monitored with Prometheus and Grafana. Prometheus scrapes the API's `/metrics` endpoint, and Grafana queries Prometheus to display the collected time-series data. Jaeger receives the API's OpenTelemetry traces.

Prerequisites: Docker Engine and the Docker Compose v2 plugin (`docker compose`). If Docker reports `unknown command: docker compose`, install the Compose v2 plugin before starting the stack.

## Start the stack

From this directory, build the API image and start all services:

```bash
docker compose up --build -d
```

Check service status and logs:

```bash
docker compose ps
docker compose logs -f fastapi prometheus grafana
```

Open these local services:

- FastAPI: <http://localhost:8000>
- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000> (default first-run login: `admin` / `admin`)
- Jaeger: <http://localhost:16686>

Grafana is provisioned with Prometheus as its default data source and a **NetPulse API** dashboard. Open **Dashboards > NetPulse > NetPulse API** to see request rate and cumulative request count by handler. In Prometheus, open **Status > Targets** and verify that `netpulse-api` is `UP`. Visit `http://localhost:8000/metrics` to inspect the raw metrics.

Generate sample traffic by visiting `/`, `/devices`, `/device-details`, or `/error` several times. Allow at least one Prometheus scrape interval (15 seconds) for new samples to appear.

Stop the stack with `docker compose down`. The Prometheus and Grafana data volumes are retained; add `-v` only if you intend to delete that stored data.

## What is PromQL?

PromQL means **Prometheus Query Language**. It selects, filters, aggregates, and calculates values from metrics stored in Prometheus. SQL queries rows and columns in relational databases; PromQL queries labeled time series. It does not execute FastAPI endpoints. Prometheus collects the metrics, then Grafana sends PromQL queries to Prometheus to visualize them.

| Feature | SQL | PromQL |
| --- | --- | --- |
| Full form | Structured Query Language | Prometheus Query Language |
| Data model | Rows and columns | Time-series metrics with labels |
| Typical purpose | Business data analysis | Application and infrastructure monitoring |
| Example operation | `SELECT`, `WHERE`, `GROUP BY` | Selectors, `rate()`, `sum by (...)` |

The data path in this project is:

```text
FastAPI request -> FastAPI instrumentation -> /metrics -> Prometheus scrape
                                                        -> Grafana runs PromQL queries
```

## PromQL examples

The API instrumentation exposes `http_requests_total`, a counter labeled by request handler, method, and status. Exact label values depend on requests received and the instrumentation library's handler grouping.

Select all request-count series:

```promql
http_requests_total
```

Filter to the devices handler:

```promql
http_requests_total{handler="/devices"}
```

Sum the current cumulative counts across all matching series:

```promql
sum(http_requests_total)
```

Group cumulative counts by handler:

```promql
sum by (handler) (http_requests_total)
```

For a graph of requests per second over the last five minutes, apply `rate()` to the counter before summing:

```promql
sum by (handler) (rate(http_requests_total[5m]))
```

`sum(http_requests_total)` is a cumulative total at the selected time, not the incoming request rate. Use `rate()` for per-second rates or `increase(http_requests_total[1h])` to estimate the number of requests over the last hour.