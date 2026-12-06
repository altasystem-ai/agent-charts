# Agent Charts: the open package format for AI agents

An **Agent Chart** is a versioned folder that packages something a person installs and configures on their own
machine: an agent, a team of agents, a module, a tool, a skill. Its `chart.json` says what it is, where it runs, what
it needs, what the owner chooses, which accounts it connects, what it does step by step, how it is proven, and what
may be repaired without asking again.

A chart is **data**. It names executors, checks and repair kinds from closed lists that live in the runtime's code.
Nothing in a chart is run as code, there is no templating language, and nothing is written to the machine before the
owner agrees to a plan.

## Status

**Alpha.** The format is `alta.chart/0.x`: it can still change before its 1.0. A change follows the versioning rules
of the project and is announced in the changelog of [Alta OS](https://github.com/altasystem-ai/alta).

## What is in this repository

| Path | What it defines |
|---|---|
| [spec/alta-chart-0.1.md](spec/alta-chart-0.1.md) | `alta.chart/0.1`, the Agent Chart; `alta.catalog/0.2` and `alta.license/0.2` |
| [spec/alta-index-0.1.md](spec/alta-index-0.1.md) | `alta.index/0.1`, a chart repository's index; `alta.repos/0.1`, the repositories a machine reads |
| [spec/alta-attestation-0.1.md](spec/alta-attestation-0.1.md) | `alta.attestation/0.1`, who signed which files of a chart, the index signature, the risk level |
| [spec/alta-runtime-0.1.md](spec/alta-runtime-0.1.md) | `alta.runtime/0.1`, the manifest of a runtime adapter: its verbs, capabilities, degradation |
| [schemas/](schemas/) | the JSON Schemas of these formats |
| [conformance/](conformance/) | the conformance charts of `alta.runtime/0.1` and the results a runtime must give on them |

The specifications name the code that implements them (`core/charts/`, `core/runtimes/`, ...): those paths are in
[Alta OS](https://github.com/altasystem-ai/alta), the reference implementation. A link to a page that is not part of the standard points
there too.

### Runtime conformance

`alta.runtime/0.1` comes with three conformance charts (`hello`, `clock`, `drill`) and the results a runtime must
give on each: the capabilities it computes and the state that follows (ok, degraded or blocked). They are in
[conformance/](conformance/), with the expected results in [conformance/expect.json](conformance/expect.json), under
the same Apache-2.0 licence as the rest of this repository: copy them into an adapter's tests. They are run with
`alta runtime test <id>` against an adapter, with fakes, which needs [Alta OS](https://github.com/altasystem-ai/alta) (its dispatcher); see
section 11 of [the runtime specification](spec/alta-runtime-0.1.md).

## Links

- Documentation: https://docs.altasystem.ai
- Registry of charts: https://registry.altasystem.ai
- Reference implementation: [Alta OS](https://github.com/altasystem-ai/alta) (`altasystem-ai/alta`), with the validators, the SDK
  (`@altasystem/sdk`) and the CLI (`alta lint`, `alta chart new`).

## Where this comes from / Contributing

While the format is `0.x`, the standard is changed in [altasystem-ai/alta](https://github.com/altasystem-ai/alta), next to the validators,
the SDK and the tests that keep it honest; a change to a format goes through an RFC there. This repository is a copy
exported by `scripts/export-agent-charts.mjs` (in altasystem-ai/alta). Please open issues and pull requests in
[altasystem-ai/alta](https://github.com/altasystem-ai/alta): a change made here would be overwritten by the next export.

## License

Apache License 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE). The names and logos are not covered by the licence.
