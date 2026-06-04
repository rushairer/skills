---
name: semver
description: Manage software version numbers following Semantic Versioning 2.0.0. Use when the user requests a version bump, new release, or needs to determine the correct version increment.
metadata:
  short-description: Manage version numbers with SemVer
---

# Semantic Versioning

## Overview

Use this skill when the user requests a version bump, asks to release a new version, or needs help determining the correct version number increment. Follows [Semantic Versioning 2.0.0](https://semver.org/).

## Version format

```
X.Y.Z
```

- **X** — MAJOR
- **Y** — MINOR
- **Z** — PATCH

Leading zeros are forbidden: `1.0.0` is valid, `01.02.03` is not.

## Increment rules

### PATCH (Z+1)

Backwards-compatible bug fixes only.

Typical scenarios:
- Fix a crash
- Fix a display error
- Fix a calculation bug
- Patch a security vulnerability

### MINOR (Y+1)

Backwards-compatible new functionality.

Typical scenarios:
- New feature, page, or component
- New API endpoint
- Mark a feature as deprecated
- Large batch of non-breaking improvements

### MAJOR (X+1)

Incompatible API changes.

Typical scenarios:
- Remove a public API or feature
- Change existing API behavior in a breaking way
- Change data model or storage format (incompatible with old data)
- Remove a previously deprecated feature
- Raise the minimum OS version

## Pre-release versions

Append `-` and an identifier after the patch number:

```
1.0.0-alpha
1.0.0-alpha.1
1.0.0-beta
1.0.0-rc.1
```

Pre-release versions have lower precedence than the normal version: `1.0.0-alpha < 1.0.0`.

Common identifiers:
- `alpha` — internal testing, incomplete features
- `beta` — public testing, features mostly complete
- `rc` (Release Candidate) — candidate for release

## Build metadata

Append `+` and an identifier after the version:

```
1.0.0+001
1.0.0+20130313144700
1.0.0-beta+exp.sha.5114f85
```

Build metadata is ignored when comparing precedence.

## Precedence

```
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta
< 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0
```

## Initial development (0.y.z)

When the major version is zero, anything may change at any time.

- Start from `0.1.0`
- Increment MINOR for each subsequent release
- Publish `1.0.0` when the public API is stable

## Workflow

### 1. Determine the version

If the user specifies a version, validate it.

If not, infer from the changes:

| Change type | Version bump |
|------------|-------------|
| Breaking API change | MAJOR |
| New backwards-compatible feature | MINOR |
| Backwards-compatible bug fix | PATCH |
| Feature deprecation only | MINOR |
| Removal of deprecated feature | MAJOR |

### 2. Update the version

Read the current version, apply the increment, output the new version.

### 3. Coordinate with changelog

When releasing:
1. Determine the new version (per SemVer)
2. Update the CHANGELOG.md version block
3. Update version comparison links

## Git tag format

```bash
git tag v1.2.3 -m "Release version 1.2.3"
```

- Tag name has `v` prefix: `v1.2.3`
- Version number itself has no prefix: `1.2.3`

## Validation regex

```
^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-((?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$
```

## Notes

- A released version must never be modified; any fix requires a new release
- Before deprecating a feature, at least one minor version must include the deprecation notice
- If a version number error is discovered, do not revert — release a new version to correct it
- Version numbers communicate intent; be deliberate with MAJOR increments
