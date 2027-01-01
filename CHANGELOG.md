# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- A run cut off by `--max-calls` no longer reports an effect for an arm it did not finish. It
  compared the first items of that arm with the control over all of them. Cut-off arms, and arms
  that were never reached, are listed with how many trials they ran. `p(Holm)` is corrected over
  every arm that was planned, with p = 1 for those, and not only over the arms that finished.
- When the control itself was cut off, its confusions say so. With no control trial at all the
  report no longer says that every one was right.
- Reports of cut-off runs that an older version saved stay as they were written. Run the same
  command with the same `--out` and `--experiment-id` to write one again. With `--max-calls 0`
  that calls no model.
- The MDE is `n/a`, not 0.0pp, when the paired differences do not vary, for example when every
  answer is right.
- A run with the mock says that the mock answered, not "live model calls", and that it is seeded.
  `report.json` has `trials.answered_by_mock`. `report.md` says seeded too.
- `toolsweep factors` takes the suite as a second argument and lists the `catalogue.size` levels
  the sweep uses. Without it, it says that they depend on the suite.
- When the model's address stops answering, or drops the connection, the error names the run
  folder and the `--experiment-id` to go on with, quoted so that it can be pasted.
- The sweep is called what it is: one factor at a time, not factorial.

## [0.1.0] - 2026-09-02

First release. A controlled, factorial sweep over tool-schema variables, with a mandatory
control arm and confidence intervals on every reported effect.

### Added

- Eight schema factors, each a pure, idempotent `Catalogue -> Catalogue` transform:
  `naming.scheme`, `naming.synonyms`, `description.length`, `description.negative`,
  `enum.wording`, `schema.nesting`, `params.required`, `catalogue.size`.
- Four protocol adapters, in and out: MCP `tools/list`, OpenAI tools, Anthropic tools, raw
  JSON Schema. Format is detected, or refused rather than guessed.
- Rename-map resolution for expected labels, argument paths and enum values, so a naming or
  nesting experiment scores what the model actually saw. Guarded by
  `tests/test_rename_map.py`.
- Statistics: paired-by-item bootstrap CI, paired permutation p-values, Holm correction
  across the family, and a reported MDE. An `Effect` cannot be constructed without its
  interval.
- Three reported states, kept distinct: a measured effect, an *inert* level that produced a
  catalogue identical to the control, and a factor that is *not measurable* on this
  catalogue at all.
- Providers: a deterministic seeded mock with one planted confusion effect, a cassette
  replayer that refuses to load a fixture without a `_provenance` label, and any
  OpenAI-compatible `/v1/chat/completions` endpoint.
- Cost controls: `--dry-run` prints the exact call count and an estimated token count before
  spending anything, `--max-calls` is a hard stop, and a content-addressed on-disk cache
  keyed including `repeat_index`.
- CXS v0.1 output: `manifest.json`, `interventions.json`, append-only `trials.jsonl`,
  `outcomes.jsonl`, `report.json` and `report.md`, with conformance asserted against the
  vendored schemas on a real run of the demo.
- Resume and re-score: a rerun into the same experiment id re-scores existing trials without
  calling anything.
- `examples/crm/`: a fictional 20-tool CRM catalogue with two deliberate near-synonym
  clusters, a 40-item suite, and a synthetic cassette.

### Not included, deliberately

- Automatic rewrite suggestions. See the README on DSPy PRs #8928 and #9223.
- Interaction effects between factors, `tool.order` / `param.order`, tool retrieval
  systems, and multi-turn tool use. All tracked as issues rather than shipped as stubs.

[Unreleased]: https://github.com/jimmyjames177414/toolsweep/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/jimmyjames177414/toolsweep/releases/tag/v0.1.0
