---
description: "Validate WDL documents and report lint warnings with the sprocket check and sprocket lint commands, locally or in CI."
---

# `sprocket check` and `sprocket lint`

The `check` and `lint` subcommands allow you to check a WDL file or set of WDL files to ensure that
(a) they are valid WDL and (b) to report any warnings about the WDL files (described in further
detail below).

With respect to checking if WDL files are well-formed, a non-zero exit code will be emitted if
invalid WDL is encountered. This means `sprocket check` or `sprocket lint` can be integrated nicely
into a continuous integration pipeline to ensure files remain valid. The
[Sprocket GitHub action](https://github.com/stjude-rust-labs/sprocket-action) provides an easy way
to do that on GitHub.

With respect to emitting warnings, there are two kinds of rules in Sprocket:

* **Validation rules**, which report potential issues with the form of the underlying WDL documents,
  and
* **Lint rules**, which are generally more opinionated about writing idiomatic WDL but are not
  strictly form issues.

`sprocket check` only emits validation diagnostics unless you provide the `-l, --lint` flag, which
enables lint diagnostics.

`sprocket lint` emits both validation warnings and lint warnings — it is essentially an alias for
`sprocket check -l`.

See the [lint and validation rule reference](/reference/lint-rules) for every available rule. You
can also use [`sprocket explain <RULE>`](/reference/cli/explain) to read a rule's explanation and
examples in the terminal.

## JSON reports

Use `--report-mode json` with `check`, `check --lint`, or `lint` to write a JSON diagnostic
report to standard output:

```shell
sprocket --report-mode json check workflow.wdl
sprocket --report-mode json check --lint workflow.wdl
sprocket --report-mode json lint workflow.wdl
```

To select JSON reports in `sprocket.toml`, set:

```toml
[common]
report_mode = "json"
```

An explicit `--report-mode` overrides this setting. The default mode is `full`.

The report is one JSON object followed by a newline. Its `files` array contains included
sources, including sources with no reported diagnostics. Each file has these fields:

| Field | Meaning |
| ----- | ------- |
| `source` | Absolute path for a local file, or URI for a remote source. |
| `hash.algorithm` | `blake3`. |
| `hash.value` | Lowercase hexadecimal BLAKE3 hash of the analyzed UTF-8 source text. |
| `diagnostics` | Array of reported diagnostics; may be empty. |

Each diagnostic has a `rule` ID (or `null` when it has no rule), a `severity`
(`error`, `warning`, or `note`), and a `labels` array that may be empty. Each label
has `primary`, `start`, and `end` fields. `primary` is `true` for the first label
and `false` for later labels. `start` and `end` are zero-based UTF-8 byte offsets
in the source; `end` is exclusive.

- `message`: the existing diagnostic message as a string.
- `help`: the existing optional help string, serialized as a string or null.
- `fix`: the existing optional fix string, serialized as a string or null.

Field names, types, and meanings are covered by the compatibility contract, while the exact
wording of `message`, `help`, and `fix` may change. Consumers may display these strings, but should
use structured fields such as `rule`, `severity`, and spans for programmatic decisions.

JSON reports do not include label messages.

Existing diagnostic filters, baseline suppression, and command failure rules also
apply to JSON reports. Remote sources are included when remote diagnostics are
enabled. Operational messages and configuration diagnostics go to standard error.
A failure before the report is written can leave standard output empty.
`--generate-baseline` writes the existing TOML baseline and emits no JSON report.

## Exceptions

Diagnostic exceptions allow individual validation or lint rules to be ignored in certain contexts.

Given the following WDL document:

```wdl
version 1.4

workflow example {
  input {
    String unused_input
  }
}
```

The [`UnusedInput`](/reference/lint-rules#unusedinput) rule reports `unused_input`.

There are multiple ways to add an exception for this rule.

### Source comments

Exception comments use `#@ except: <RULES>`, where `RULES` is a comma-separated list of rule IDs.

The comments can either be applied to the entire document:

```wdl
#@ except: UnusedInput

version 1.4

workflow example {
  input {
    String unused_input
  }
}
```

Or on individual items:

```wdl
version 1.4

#@ except: UnusedInput
workflow example {
  input {
    String unused_input
  }
}
```

Running `sprocket lint` with either form suppresses the `UnusedInput` warning.

### `sprocket.toml`

In the [sprocket config file], the `check` table accepts a list of rule IDs or tags to disable.

For example:

```toml
[check]
disable = ["UnusedInput"]
```

Running `sprocket lint` with this configuration suppresses the `UnusedInput` warning.

### CLI arguments

Exceptions can also be specified from the command line with the repeatable `--off <RULE>` option.
The value can be a rule ID or tag.

For example, running:

```shell
sprocket lint --off UnusedInput
```

This also suppresses the `UnusedInput` warning.

## Baselines

Adopting `sprocket check` on an existing codebase often surfaces a large number of pre-existing
diagnostics. Fixing all of them before turning on CI enforcement can be impractical, but you may
still want `sprocket check` to catch _new_ issues introduced by future work.

A **baseline** captures the set of diagnostics that exist today and excludes them from both
`sprocket check`'s output and its exit code calculation. Any diagnostic _not_ in the baseline still
surfaces, so newly introduced issues fail CI while the existing backlog is cleaned up on your own
schedule.

### Generating a baseline

Run `sprocket lint` (or `sprocket check`) with `--generate-baseline`:

```shell
sprocket lint --generate-baseline
```

This writes a `sprocket-baseline.toml` file in the current directory containing every diagnostic
emitted by the run. Subsequent runs of `sprocket check` or `sprocket lint` automatically discover
the baseline and suppress matching diagnostics.

To override the default location, set `baseline` under the `[check]` table in your [sprocket config file]:

```toml
[check]
baseline = "path/to/sprocket-baseline.toml"
```

To ignore the baseline for a single run (e.g., to see the full set of diagnostics), pass
`--no-baseline`.

### Stale entries

If the baseline contains entries that no longer match any diagnostic in the current run — for
example, because the underlying code was fixed — `sprocket check` fails and reports the stale
entries with a suggestion to regenerate the baseline.

### Editor integration

The Sprocket LSP also respects `sprocket-baseline.toml`, so baselined diagnostics are suppressed in
the editor as well as in CI.

## Rule configuration

### Severity

Every analysis and lint rule can be configured in a `[check.rules.<RULE>]` table in the
[sprocket config file]. Each table accepts a `severity` of `off`, `note`, or `warning`:

```toml
[check.rules.UnusedInput]
severity = "note"

[check.rules.MetaSections]
severity = "warning"

[check.rules.MutableContainerTag]
severity = "off"
```

Severities can also be set from the command line with the repeatable `--warn <RULE>`,
`--note <RULE>`, and `--off <RULE>` options. Command-line severities override the configuration
file, `--warn` takes precedence over `--note`, and `--off` takes precedence over both.

### Options

Some lint rules have additional options, which are set in the rule's table.
`sprocket explain <RULE>` lists the options for a rule. See the
[lint and validation rule reference](/reference/lint-rules) for details on each rule.

| Rule | Option | Description |
| ------ | -------- | ------------- |
| `BashSetSyntax` | `bash_set_options` | Options that must be set in `command` sections |
| `DeclarationName` | `allowed_names` | Names to ignore |
| `SnakeCase` | `allowed_names` | Names to ignore |
| `UnknownRuntimeKeys` | `allowed_runtime_keys` | Runtime keys to ignore |

For example, to ignore the `foo` runtime key:

```toml
[check.rules.UnknownRuntimeKeys]
allowed_runtime_keys = ["foo"]
```

`SnakeCase` and `DeclarationName` each have their own `allowed_names` list.

[sprocket config file]: /concepts/configuration
