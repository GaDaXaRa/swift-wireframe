# ADR-0004: Ship Wireframe as a standalone public repository

- **Status**: accepted
- **Date**: 2026-07-27

## Context

[ADR-0003](0003-standalone-package.md) extracted the kit into a separate local
SPM package and deliberately deferred publishing it: with one consumer,
versioning would only have slowed iteration.

That condition no longer holds. The kit is stable, has its own tests, DocC
catalog and README, and the boundary has held: it still depends only on SwiftUI
and Observation. Keeping it inside the app repository now costs more than it
saves — its history is entangled with an app it does not know about, and anyone
wanting to use it would have to vendor a subdirectory.

## Decision

Wireframe lives in its own public repository, versioned with semantic version
tags. The reference app consumes it as a remote package
(`.package(url:from:)`) instead of `.package(path:)`.

The kit's decision records travel with it: the three that explain its design
were copied here and renumbered (`0001`–`0003`), as
[ADR-0003](0003-standalone-package.md) anticipated. The app's records stay in
the app repository.

## Alternatives considered

- **Keep the local path dependency** — simplest, and what
  [ADR-0003](0003-standalone-package.md) chose; but the kit stays unusable by
  anyone else and its history stays mixed with the app's.
- **A monorepo with `git subtree`** — one repository, both products, history
  preserved on both sides; the subtree workflow is a recurring tax on every
  contributor for a two-package project.
- **Preserve the extracted history via `git subtree split`** — considered and
  rejected: the commits describing these files predate the extraction and are
  written in terms of the app (`Presentation/Core`), which reads as noise in a
  standalone kit. The full trail remains in the app repository.

## Consequences

- The kit is installable by URL and reusable outside this project.
- Its history starts fresh at the extraction point. The path from
  `Presentation/Core` to a package is recorded in these ADRs and in the app
  repository's history, not in this repo's log.
- **Release ordering matters**: the app cannot resolve its dependency until this
  repository is pushed *and* tagged. A tag must exist before the app's
  `Package.swift` switch is committed.
- Breaking changes now need a major version bump instead of a compiler error in
  a single workspace — the cost of the boundary being real.
