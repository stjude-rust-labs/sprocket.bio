---
description: "Choose a backend for WDL tasks and compare host, Docker, Slurm, LSF and TES execution."
---

# Execution backends

Sprocket evaluates the workflow in its own process. It sends all task commands in a run to one
backend. Choose the backend that can access your data and provide the resources your tasks need.

## Backend support matrix

These are the reference environments for Sprocket 1.0 qualification. Qualification and maintainer
review are still in progress. The [execution model](/concepts/execution-model) describes what
happens before and after dispatch.

| Backend and configuration type | Reference platform and prerequisites | Limits and differences |
| --- | --- | --- |
| [Local](/reference/configuration#run-backends-name-local) · `local` | Linux or macOS with Bash and the task's tools installed | Runs directly as your user. Use trusted WDL only. CPU and memory settings govern scheduling without enforcing process limits. |
| [Docker](/reference/backends/docker) · `docker` | Linux, Docker daemon, Linux images and access to bind-mounted paths | Default backend. The daemon determines available capacity. Swarm managers run tasks as services. |
| [Slurm + Apptainer](/reference/backends/slurm) · `slurm_apptainer` | Linux, Slurm 25.05.0+, shared storage and Apptainer 1.3.6+ | Configure partition limits. Slurm controls job placement and queuing. |
| [LSF + Apptainer](/reference/backends/lsf) · `lsf_apptainer` | Linux, LSF 10.1.0+, shared storage and Apptainer 1.3.6+ | Configure queue limits. LSF controls job placement and queuing. |
| [Task Execution Service](/reference/backends/tes) · `tes` | Linux client, HTTPS TES service, credentials and shared object storage | The service handles resource limits, remote input fetching and object retention. |

Both schedulers run task commands through Apptainer. The submission host and compute nodes must
share the input, working and image cache paths. Install the scheduler tools on the submission host
and make Apptainer available for image pulls and execution. There is no separate `apptainer` type.

## Backend configuration

With no backend settings, Sprocket uses Docker. To choose a named backend, set `run.backend` to
the name of an entry in `run.backends`. For example, the following configuration selects Docker
and also defines a host option for trusted tasks.

```toml
[run]
backend = "containers"

[run.backends.containers]
type = "docker"

[run.backends.host]
type = "local"
```

If you omit `run.backend` and define any backends, one must be named `default`. A missing name
or an unavailable backend fails the run. Sprocket never switches to a different backend to
recover. A task with multiple container image candidates can try another image on the selected
backend.

## Behavior across backends

- Sprocket rejects CPU and memory requests above known limits by default. Configure
  [resource limit behavior](/concepts/configuration#overriding-task-cpu-and-memory-requirements)
  to try with the maximum available instead. The scheduler or TES service can still reject a job.
- In the default `slow` failure mode, Ctrl-C lets executing work finish. Press Ctrl-C again to
  request termination. In `fast` mode the first interrupt requests termination. Forcing Sprocket
  to exit while cancellation is in progress can leave remote work running.
- [Retries](/reference/cli/run#retries) apply to the task. An exhausted failure prevents dependent
  calls from starting. A [cache hit](/concepts/call-caching) reuses a successful result without
  dispatching a command. The backend type participates in the cache key.
- WDL `stdout()` and `stderr()` expose the task's two streams. [Outputs and provenance](/concepts/provenance)
  remain available after normal cleanup. Docker removes containers by default. Scheduler records
  and TES objects follow site retention policies.
- Check [execution metrics](/concepts/execution-metrics) for the selected backend, attempts, exit
  statuses and cache hits. A completed command may have returned an unacceptable exit code. Use
  the run outcome to determine success.

## Container protocol support

Docker accepts `docker://` images. TES accepts `docker://`, `library://` and `oras://` subject to
service support. The Apptainer backends also accept local `file://` SIF images. Local runs the
command directly on the host. See [containers](/concepts/containers#container-protocol-support)
for the protocol details.
