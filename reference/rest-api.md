---
title: REST API
description: "Reference for the REST API exposed by the experimental sprocket dev server command."
---

## REST API

::: danger Caution
This API is part of the beta release of the [`server`](/reference/cli/dev/server) command. This
functionality is considered experimental and may change in future releases.
:::

The server exposes a REST API for managing workflow executions. Interactive documentation is
available at `/api/v1/swagger-ui` when the server is running, and the OpenAPI specification can be
retrieved from `/api/v1/openapi.json`.

To start a server, see [`sprocket dev server`](/reference/cli/dev/server). To submit a run from the
command line instead of calling the API directly, see
[`sprocket dev server submit`](/reference/cli/dev/server-submit).

### Server

- `GET /api/v1/info` - Get server metadata, including `failure_mode` (`slow` or `fast`),
  `output_dir`, and shutdown `state` (`running`, `draining`, or `canceling`).

### Runs

Runs represent individual workflow executions.

- `POST /api/v1/runs` - Submit a new workflow. Returns `503 Service Unavailable` while the server
  is shutting down.
- `GET /api/v1/runs` - List runs. Supports [pagination](#pagination) and an optional `?status=`
  filter (e.g., `?status=running`).
- `GET /api/v1/runs/{uuid}` - Get run details, including the execution `backend` the run used.
- `POST /api/v1/runs/{uuid}/cancel` - Cancel a running workflow.
- `GET /api/v1/runs/{uuid}/outputs` - Get run outputs.
- `GET /api/v1/runs/{uuid}/metrics` - Get attempts, timing, constraints, retry causes, data movement,
  and available resource utilization for a run.
- `GET /api/v1/runs/{uuid}/tasks` - List a run's tasks. Supports [pagination](#pagination) and an
  optional `?status=` filter.
- `GET /api/v1/runs/{uuid}/tasks/counts` - Get per-status task counts for a run.

### Sessions

Sessions group related workflow submissions. Each `sprocket run` invocation creates its own session,
while a running `sprocket dev server start` instance creates a single session at startup that is
shared by all workflows submitted to it.

- `GET /api/v1/sessions` - List sessions. Supports [pagination](#pagination).
- `GET /api/v1/sessions/{uuid}` - Get session details.

### Tasks

Tasks represent individual task executions within a workflow run.

- `GET /api/v1/tasks` - List tasks. Supports [pagination](#pagination) and optional `?run_uuid=` and
  `?status=` filters.
- `GET /api/v1/tasks/{name}` - Get task details.
- `GET /api/v1/tasks/{name}/logs` - Get task logs. Supports [pagination](#pagination) and an
  optional `?source=` filter.

Task responses include the task's fully qualified WDL call ID, zero-based attempt number, resolved
execution constraints, retry cause, scheduler submission time, and available resource utilization.
They also include `external_id`, the ID the backend assigned to the attempt: the job ID for LSF and
Slurm, or the task ID for TES. It is `null` for other backends and for attempts that were never
submitted.
The constraints include the resolved retry policy and curated `preemptible`, `max_cpu`, and
`max_memory` hints. See [Execution Metrics](/concepts/execution-metrics) for field semantics and
collection sources.

### Pagination

List endpoints use cursor-based pagination with two query parameters:

- `limit` - Number of records to return, from `1` to `1000` (default: `100`).
- `next_token` - Opaque cursor string from the previous response's `next_token` field.

Omit `next_token` for the first page. If more records remain, the response includes `next_token`;
pass that value back unchanged alongside the same filter parameters to request the next page, and
stop when `next_token` is omitted. Out-of-range `limit` values and invalid tokens (including
numeric offset tokens from earlier Sprocket versions) return `400 Bad Request`.

### Example usage

#### Starting the server

```shell
# Start server allowing workflows from a local directory
sprocket dev server start \
  --allowed-file-paths /home/user/workflows \
  --port 8080

# Start server allowing workflows from GitHub
sprocket dev server start \
  --allowed-urls "https://raw.githubusercontent.com/" \
  --port 8080
```

#### Submitting a workflow

```shell
# Submit a workflow via the API
curl -X POST http://localhost:8080/api/v1/runs \
  -H "Content-Type: application/json" \
  -d '{
    "source": "/home/user/workflows/hello.wdl",
    "inputs": {
      "name": "World"
    }
  }'
```

#### Checking run status

```shell
# Get run details
curl http://localhost:8080/api/v1/runs/{run_uuid}

# List the first page of running workflows
curl "http://localhost:8080/api/v1/runs?status=running&limit=50"

# Fetch the next page using `next_token` from the previous response
curl "http://localhost:8080/api/v1/runs?status=running&limit=50&next_token=<token>"

# Get execution metrics for one run
curl http://localhost:8080/api/v1/runs/{run_uuid}/metrics
```
