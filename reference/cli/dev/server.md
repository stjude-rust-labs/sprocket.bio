---
description: "Run Sprocket as an HTTP server to submit and monitor WDL workflows remotely through a REST API with sprocket dev server."
---

# `sprocket dev server`

::: danger Caution
This document describes the beta release of the `server` command. This functionality is considered
experimental and may change in future releases.
:::

`sprocket dev server` is a group of run-management commands built around running Sprocket as an HTTP
server, enabling remote workflow submission and monitoring through a
[REST API](/reference/rest-api). This is useful for scenarios where you want to submit workflows
from a separate machine or integrate Sprocket into larger systems.

The group provides the following subcommands:

| Subcommand | Description |
| -------- | ------------- |
| [`start`](#starting-the-server) | Run the HTTP API server for run execution. |
| [`submit`](/reference/cli/dev/server-submit) | Submit a workflow to a running server. |
| [`status`](#managing-runs) | Show the status of one or all runs. |
| [`inspect`](#managing-runs) | Show detailed information about a run. |
| [`metrics`](#metrics) | Report attempts, timing, constraints, and resource utilization for a run. |
| [`cancel`](#managing-runs) | Cancel a running or queued run. |
| [`retry`](#managing-runs) | Retry a previous run, optionally with input overrides. |

## Overview

Server mode provides:

- **Remote workflow submission** via REST API.
- **Real-time monitoring** of running workflows.
- **Provenance tracking** with a SQLite database.
- **Concurrent execution** of multiple workflows.

The server shares the same execution engine as `sprocket run`, ensuring consistent behavior between
CLI and server-submitted workflows. All evaluations in one server process share backend resource
limits and monitoring.

## Starting the server

```shell
sprocket dev server start --allowed-file-paths /path/to/workflows
```

At least one of `--allowed-file-paths` or `--allowed-urls` must be specified to indicate where
workflow sources can be loaded from.

The server listens on `127.0.0.1:8080` by default. For remote access, keep this default and
[put an authenticating reverse proxy on the same host](#security-considerations).

## Command-line options

| Option | Description |
| -------- | ------------- |
| `--host <HOST>` | Host to bind to (default: `127.0.0.1`) |
| `--port <PORT>` | Port to bind to (default: `8080`) |
| `--allow-non-loopback` | Acknowledge that the server will accept unauthenticated requests outside loopback. Available only on `start`. |
| `--database-url <URL>` | Database path. When omitted, defaults to `sprocket.db` within the output directory. When provided, relative paths resolve from the current working directory. |
| `-o, --output-dir <DIR>` | Output directory for workflow results (default: `./out`) |
| `--allowed-file-paths <PATH>` | Allowed file paths for file-based workflows (can be repeated) |
| `--allowed-urls <URL>` | Allowed URL prefixes for URL-based workflows (can be repeated) |
| `--allowed-origins <ORIGIN>` | Allowed CORS origins (can be repeated) |

## Configuration

Server settings can also be configured in `sprocket.toml`:

```toml
[server]
host = "127.0.0.1"
port = 8080
allowed_file_paths = ["/path/to/workflows"]
max_concurrent_runs = 500
orphan_timeout_minutes = 5

[server.database]
url = "sqlite://sprocket.db"

[server.engine]
output_dir = "./out"
# Other engine configuration (same options as [run] section)
```

### Configuration options

| Option | Type | Default | Description |
| -------- | ------ | --------- | ------------- |
| `host` | String | `"127.0.0.1"` | Server bind address or client destination. Starting a server outside loopback requires `--allow-non-loopback`. |
| `port` | Integer | `8080` | Port to bind |
| `allowed_file_paths` | List | `[]` | Allowed local paths for workflow sources |
| `allowed_urls` | List | `[]` | Allowed URL prefixes for workflow sources |
| `allowed_origins` | List | `[]` | CORS allowed origins |
| `max_concurrent_runs` | Integer | None | Maximum concurrent workflow executions |
| `database.url` | String | None | Database path. When omitted, defaults to `sprocket.db` within the output directory. When provided, relative paths resolve from the current working directory (not the output directory). |
| `orphan_timeout_minutes` | Integer | `5` | Minutes without a server heartbeat before its active runs are marked `orphaned`; must be at least `1` |
| `engine.output_dir` | Path | `"./out"` | Directory for workflow outputs |
| `engine` | Object | `{}` | Engine configuration (see execution backends) |

## Managing runs

Once a server is running, you can manage its runs from the command line without talking to the REST
API directly. These subcommands connect to the server using the `--host` and `--port` options
(falling back to the `[server]` section of your `sprocket.toml` when not provided). A run may be
referenced either by its UUID or by its human-readable generated name (e.g. `happy-dolphin-42`).

### `status`

Show the status of one run, or list all runs when no run is given:

```shell
# List all runs
sprocket dev server status

# Show a single run, filter the list, or emit raw JSON
sprocket dev server status happy-dolphin-42
sprocket dev server status --status running --limit 50
sprocket dev server status --json
```

### `inspect`

Show detailed information about a run, including per-status task counts and the output directory.
Pass `--detailed` for a per-task breakdown, or `--json` for the raw response:

```shell
sprocket dev server inspect happy-dolphin-42 --detailed
```

### `metrics`

Report execution metrics for a run, including attempts, retries, timing, resolved constraints, and
available resource utilization:

```shell
# Render a human-readable report
sprocket dev server metrics happy-dolphin-42

# Match fully qualified call IDs containing "align"
sprocket dev server metrics happy-dolphin-42 --call align

# Emit the API response as JSON
sprocket dev server metrics happy-dolphin-42 --json
```

The `--call` filter and `--json` may be combined. For field definitions, units, collection sources,
and limitations, see [Execution Metrics](/concepts/execution-metrics).

### `cancel`

Cancel a queued or running run:

```shell
sprocket dev server cancel happy-dolphin-42
```

### `retry`

Resubmit a previous run, reusing its source, target, and inputs as the base. Any overrides use the
same input syntax as [`submit`](/reference/cli/dev/server-submit) (`key=value`, `@file`, and
repeated keys that append to arrays), and take precedence over the original run's values:

```shell
sprocket dev server retry happy-dolphin-42 workflow.threads=8
```

## REST API

The server exposes a REST API for managing workflow executions, covering server metadata, runs,
sessions, and tasks. Interactive documentation is available at `/api/v1/swagger-ui` while the server
is running.

See the [REST API reference](/reference/rest-api) for every endpoint and for examples of starting a
server, submitting a workflow, and checking run status with `curl`.

## Output directory

The server uses the same output directory structure as `sprocket run`. For details on directory
layout, provenance database, and output indexing, see the
[Provenance Tracking](/concepts/provenance) documentation.

## Security considerations

::: warning
Sprocket has no built-in authentication or authorization. **Private-network placement alone is not
authentication.** Anyone who can reach the server can submit workflows, read task logs and outputs,
and cancel other users' runs.
:::

Share a server only among users who can share data and execution privileges. Workflows can use
the files, credentials, and compute resources available to the execution backend. Give the backend
only the permissions it needs. Restrict workflow sources to reviewed directories or URL prefixes
you control. Source allowlists do not isolate users or sandbox workflow commands.

### Remote access through a reverse proxy

Keep Sprocket on loopback and expose only the proxy's HTTPS port. Other processes that share the
host's loopback network can bypass the proxy. Keep untrusted users and workloads off that network.

Use your proxy's documentation to configure these controls for your environment.

- **Access.** Authenticate clients and grant access only to users and services authorized to run
  workflows and see shared results. Apply this policy to every route, including Swagger UI and the
  OpenAPI document. Deny access if the identity provider is unavailable.
- **TLS.** Terminate TLS at the proxy. Use a client that verifies the proxy's certificate and
  supports its authentication method. The Sprocket CLI uses plain HTTP to contact the server.
- **Headers.** Sprocket trusts no request header as proof of identity. Strip client-supplied
  identity and forwarding headers. If you need forwarding metadata, have the proxy set it from
  the connection. Remove credentials and session cookies before forwarding requests to Sprocket.
- **Browser access.** Leave `allowed_origins` empty unless a browser client needs cross-origin
  access. Allow only the exact origins it needs. CORS does not authenticate clients. If browsers
  send credentials automatically, protect state-changing requests against cross-site forgery.
- **Limits.** Set a request body limit based on the largest submission you expect. Set timeouts
  for reading requests, connecting to Sprocket, and waiting for responses. A timeout does not
  cancel a submitted workflow. Check run status before retrying.
- **Logs.** Exclude credentials, cookies, query strings, and request bodies from proxy logs.
  Sprocket traces route templates without query strings. Restrict access to task logs and run
  artifacts because workflows can write secrets to them.

### Verify remote access

Before opening access and after changing the proxy or network, check the deployment from a client
machine.

| Check | Expected result |
| --- | --- |
| Connect directly to Sprocket's HTTP port. | The connection fails. |
| Send `GET /api/v1/info` through the proxy without credentials. | The proxy requires authentication. |
| Repeat as a signed-in user outside the authorized group. | The proxy denies access. |
| Repeat with a client-supplied identity header. | The proxy still denies access. |
| Request the same endpoint as an authorized user over HTTPS. | The response contains server metadata. |
| Send a request larger than the configured limit. | The proxy rejects it before Sprocket accepts a submission. |

### Binding outside loopback

If any address for `--host` or `server.host` is outside loopback, the server refuses to start
unless you pass `--allow-non-loopback` on the command line. This includes private addresses and
wildcards such as `0.0.0.0` and `::`. A configuration file cannot grant this permission. The check
only applies when starting the server.

If the proxy runs on a separate host, restrict access to the listener to that proxy and protect
the connection between hosts before opting in. The flag does not enable TLS or authenticate
requests.
