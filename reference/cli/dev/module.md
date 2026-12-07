---
description: "Create, resolve, verify, sign, and inspect reusable WDL modules with the experimental sprocket dev module command."
---

# `sprocket dev module`

::: danger Caution
Module management is experimental and may change in future releases.
:::

`sprocket dev module` creates, resolves, verifies, signs, and inspects reusable WDL modules. A
module is described by `module.json`; resolved dependencies are recorded in `module-lock.json`. The
[WDL module specification](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) defines
both files and how WDL 1.4 imports resolve against them.
[`sprocket dev doc`](/reference/cli/dev/doc#module-workspaces) documents every module it finds in a
workspace.

## Commands

| Command | Purpose |
| --- | --- |
| `init` | Create `module.json` and, unless `--no-scaffold` is used, starter files. |
| `add` | Add a local or Git dependency and update the lockfile. |
| `remove` | Remove a dependency and update the lockfile. |
| `lock` | Resolve missing or stale lockfile entries. |
| `update` | Resolve dependencies to newer versions allowed by the manifest. |
| `upgrade` | Raise manifest constraints and resolve the new versions. |
| `tree` | Print the resolved dependency tree. |
| `list` | Print dependencies as a flat list. |
| `verify` | Verify the current module signature and locked dependency contents. |
| `fetch` | Populate the local module cache from the lockfile. |
| `cache clean` | Remove cached module content. |
| `sign` | Sign the module and write `module.sig`. |
| `schema` | Print the JSON schema for `module.json` to standard output. |
| `trust` | List, add, trust, or remove signing keys. |

Run `sprocket dev module <command> --help` for each command's complete options.

## Create a module

```shell
mkdir example-module
cd example-module
sprocket dev module init --name example-module --license MIT
```

By default, `init` creates `module.json`, `index.wdl`, and `README.md`. The manifest can describe
authors, an entrypoint, documentation, tools, excluded paths, and dependencies. Module versions come
from Git tags rather than a `version` field in `module.json`.

Files that match an `exclude` pattern are not part of the module: they are skipped by content
validation, hashing, and signing, and they cannot be imported. A test harness can stay beside the
module files and still run directly from a local checkout.

## Add and lock dependencies

A dependency can use a local path, a full Git URL, or hosted shorthand such as `owner/repository`:

```shell
sprocket dev module add stjude-rust-labs/example-workflows
sprocket dev module add common ../common
sprocket dev module lock --locked
```

Use `--name` to select an alias, or choose a Git revision with `--version`, `--tag`, `--branch`, or
`--commit`. A commit selector may be any unique 4–40 character SHA prefix.
[`sprocket run`](/reference/cli/run) and
[`sprocket dev server submit`](/reference/cli/dev/server-submit) regenerate a missing or stale
lockfile before execution.

## Import a module

A WDL 1.4 document in a module imports a dependency by the name it has in `module.json`, without
quotes. The name alone resolves to the dependency's entrypoint (`index.wdl` unless the manifest sets
`entrypoint`), and a sub-path such as `common/bam` resolves to `bam.wdl` in the dependency:

```wdl
version 1.4

import common
import { sort as sort_bam } from common/bam
```

The first import makes the entrypoint's tasks and workflows available as `common.<name>`. The
second brings the `sort` task from `bam.wdl` into scope as `sort_bam`. `import * from common` brings
everything from the entrypoint into scope without a namespace. See
[import forms](https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md#-import-forms) in the WDL 1.4
specification.

## Verify and trust modules

```shell
sprocket dev module verify
sprocket dev module verify --require-signatures --locked
sprocket dev module sign
sprocket dev module trust list
```

Signer changes require confirmation by default. `tofu` trusts the first key seen for a new
dependency and prompts on later changes; `auto-accept` accepts and reports every signer change. Use
`--trust-mode` on commands that update the lockfile to override the configured behavior.

## Configuration

Module resolution uses the `[modules]` table in [`sprocket.toml`](/concepts/configuration):

```toml
[modules]
default_git_platform = "github"
max_transfer_bytes = "2GiB"
trust_mode = "confirm"
```

`default_git_platform` controls how `owner/repository` shorthand expands. `max_transfer_bytes` caps
data accepted from one Git fetch and also accepts `"unlimited"`. `trust_mode` accepts `"confirm"`,
`"tofu"`, or `"auto-accept"`.

Fetched modules are cached in `<CACHE DIR>/sprocket/modules`, where `<CACHE DIR>` is the platform's
cache directory (`~/Library/Caches` on macOS, `$XDG_CACHE_HOME` or `~/.cache` on Linux, and
`%LOCALAPPDATA%` on Windows). If that directory cannot be determined, Sprocket uses
`./.sprocket/cache/modules`. Set `cache_path` in `[modules]` to use another location.
