# Architecture Decision Records

Each ADR captures **why** a decision was made, which alternatives lost, and what
it costs — the part the DocC catalog (which describes how the kit works *today*)
deliberately leaves out.

ADRs are immutable: when a decision changes, add a new record that supersedes
the old one instead of editing it. Only decisions that are expensive to reverse
belong here.

| # | Decision | Status |
|---|----------|--------|
| [0001](0001-routes-as-values-with-a-destination-registry.md) | Routes as values, resolved by a destination registry | accepted |
| [0002](0002-wireframe-owns-presentation.md) | A wireframe owns all presentation; modals nest as child wireframes | accepted |
| [0003](0003-standalone-package.md) | Extract the domain-agnostic core into its own SPM package | accepted |
| [0004](0004-standalone-public-repository.md) | Ship Wireframe as a standalone public repository | accepted |

Records 0001–0003 were written while the kit still lived inside the reference
app that originated it, and were carried over when it moved to this repository
(see [ADR-0004](0004-standalone-public-repository.md)). They mention that app
for context; the kit itself has never depended on it.

New records start from [the template](0000-template.md).
