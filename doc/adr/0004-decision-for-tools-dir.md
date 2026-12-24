---
adr_name: ADR 0004
title: Package Scripts in a Top-Level tools/
date: 2024-01-26T23:45:00-08:00
updated: 2026-12-26T16:00:00-08:00
status: Approved
---

## Problem Statement

A repository collects scripts that are not its product: generators, metadata
fixers, checks on its packages, helpers a maintainer runs by hand. Without a
place of their own, they end up in the repository root, next to the source they
act on, or wherever their first author happened to be working.

## Context

[ADR 0003][] gives `build/` the code that builds, checks and lands a repository.
Its shared parts are copied between repositories, so it is no place for scripts
that only make sense next to one repository's packages.

In a monorepo ([ADR 0002][]) such a script usually acts on every package at
once. A script that rewrites the metadata every package has to agree on, for
instance, belongs to none of the packages, and so it belongs at the workspace
root.

### Exemplary Prior Art

[Node.js][], the [Web Platform Tests][] and [Test262][] each keep their
development scripts in a top-level `tools/` directory.

## Decision

Scripts that generate from, check or release a repository's packages go in a
top-level `tools/` directory. It makes no difference whether CI or a maintainer
runs them. A script that looks after the repository itself goes in `build/`,
also when a maintainer runs it by hand.

## Results

What looks after the repository is in `build/`, and what looks after its
packages is in `tools/`. Knowing what a script acts on tells a contributor where
to find it. A repository with no packages may not need a `tools/` directory at
all.

<!-- BEGIN LINK DEFINITIONS -->

[ADR 0002]: 0002-decision-for-monorepos.md
[ADR 0003]: 0003-decision-for-build-dir-logic.md
[Node.js]: https://github.com/nodejs/node/tree/main/tools
[Web Platform Tests]:
  https://github.com/web-platform-tests/wpt/tree/master/tools
[Test262]: https://github.com/tc39/test262/tree/main/tools

<!-- END LINK DEFINITIONS -->
