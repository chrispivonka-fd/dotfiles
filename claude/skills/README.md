# Curated Claude skills

This collection includes a focused subset of
[mattpocock/skills](https://github.com/mattpocock/skills), reviewed and copied
from commit `c55ee46073ed923f86ce59a5eb3b6d895095d1b7`.
The copied material remains under Matt Pocock's MIT license; see
[`LICENSE.mattpocock`](LICENSE.mattpocock).

## Delivery flow

For software design:

`grill-with-docs` -> `to-spec` -> `to-tickets` ->
`implement` or `implement-spec` ->
`definition-of-done`

- `grill-with-docs` combines the `grilling` decision-tree
  interview with `domain-modeling`, updating domain language and
  offering ADRs only for durable architectural tradeoffs. `grill-me`
  remains the lightweight, non-documenting entry point.
- `to-spec` creates the PRD-style parent design document. It settles
  deep-module interfaces and public test seams before implementation.
- `to-tickets` publishes approved GitHub issues as valuable,
  dependency-aware vertical slices with falsifiable acceptance criteria.
- `implement` owns one ticket. It can delegate module internals behind
  approved interfaces while retaining integration ownership.
- `implement-spec` automatically advances the ready-ticket frontier
  until the full task graph is complete.
- `tdd` drives red/green tracer bullets through public interfaces;
  `codebase-design` supplies the depth, locality, seam, and adapter
  discipline.
- `definition-of-done` proves every acceptance criterion and
  repository-defined quality gate, then uses `code-review` for
  independent Standards and Spec review.

Run `setup-matt-pocock-skills` once per project so the workflow knows
the issue tracker and domain-document layout.

## Everyday tasks

- `/debug-failure` narrows a failing test, build, CI job, or runtime regression
  to a cause supported by the available evidence.
- `/pr-summary` drafts a handoff from the branch diff and observed verification.

## Model routing

The dotfiles install `claude-code@latest` for current model and skill support.
Skills pin their slash-command model. The workflow agents pin the gateway model
in their own frontmatter.

| Work | Model |
| --- | --- |
| Grilling, domain/interface design, specs, review, and completion verification | `anthropic.claude-opus-5-5[1m]` |
| `to-tickets`, `tdd`, implementation, and `debug-failure` | `anthropic.claude-sonnet-5-5[1m]` |
| `setup-matt-pocock-skills` and `pr-summary` | `anthropic.claude-haiku-5-5[1m]` |

| Agent | Model and role |
| --- | --- |
| `interface-designer`, `delivery-reviewer` | Opus 5.5 for design alternatives, independent review, and gate verification |
| `delivery-implementer` | Sonnet 5.5 for full tickets and cross-module changes |
| `focused-implementer` | `amazon.ergo-1.0[1m]` for bounded text-only patches, tests, and local repairs behind an agreed interface |
| `repo-scout` | Haiku 5.5 for bounded repository lookups with file references |
| Language specialists and `container-engineer` | Sonnet 5.5 for implementation and testing |
| AWS, Terraform, PostgreSQL, and MongoDB specialists | Opus 5.5 for architecture, state, and migration work |

Interactive skills use Claude Code's question tool so their interviews and
approval cycles stay inside the turn where the skill model applies. If that
tool is unavailable and the turn ends, re-invoke the skill with the answer (or
switch the session with `/model`) because a skill model override is not
persistent across user turns.

Invoke a named workflow agent without a per-call `model` argument so its
frontmatter pin applies. The Agent tool's optional argument accepts family
aliases and takes precedence over the pin. An inline skill Claude invokes
itself keeps the current turn's model, so the delivery workflow delegates
independent Opus verification to `delivery-reviewer`. Managed allowlists and
mode restrictions can affect model selection. Use `/model` for the session and
`/tasks` for a running worker, especially when checking a model substitution.

## Local adaptations

Imported skills remain close to upstream, with targeted changes:

- `to-spec` drafts locally, distinguishes the PRD-style spec from
  ADRs, and makes interface design an explicit gate.
- `to-tickets` strengthens agile story and acceptance-criterion
  quality for GitHub issue generation.
- `implement` and `implement-spec` support single-ticket and
  automatic-loop implementation while preserving authorization boundaries.
- `code-review` includes uncommitted work and checks module depth and
  seam integrity.
- `definition-of-done` is local because upstream has no stable
  software completion-gate skill.

Do not bulk-update this directory. Review upstream changes against the pinned
revision and deliberately reapply these adaptations.
