---
name: changelog
description: Maintain CHANGELOG.md following the Keep a Changelog specification. Use when committing git changes, releasing a new version, or when the user asks to update the changelog.
metadata:
  short-description: Maintain CHANGELOG.md with Keep a Changelog
---

# Changelog

## Overview

Use this skill when the user commits git changes, requests a new release, or asks to update the changelog. The skill maintains a `CHANGELOG.md` file following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) specification.

## Workflow

### 1. Detect or create CHANGELOG.md

- Does not exist — create with the standard header
- Already exists — read current content

### 2. Analyze changes

- `git diff --staged` to inspect staged changes
- `git log --oneline -10` to understand recent commit style
- Classify each change by type: Added, Changed, Deprecated, Removed, Fixed, Security

### 3. Update the [Unreleased] section

- Insert new entries under the appropriate `### Type` heading
- Create a new heading if the type does not exist yet
- Entries must be user-facing (understandable by non-developers)

### 4. Release a version (when the user requests it)

1. Determine the version number (user-specified or inferred)
2. Move `[Unreleased]` content to `## [X.Y.Z] - YYYY-MM-DD`
3. Clear `[Unreleased]` but keep the heading
4. Update version comparison links at the bottom

## Change types

| Type | When to use |
|------|-------------|
| **Added** | New features, pages, components |
| **Changed** | Refactoring, UI adjustments, behavior changes |
| **Deprecated** | Features marked for future removal |
| **Removed** | Deleted features or dependencies |
| **Fixed** | Crash fixes, display bugs, logic errors |
| **Security** | Vulnerability patches, auth improvements |

## Entry format rules

1. Date format: ISO 8601 (`YYYY-MM-DD`)
2. Newest version first
3. Each entry starts with `- `, ends with a period
4. Group entries of the same type under one `###` heading
5. Always keep the `[Unreleased]` block at the top

## Version inference rules

- **Removed** or breaking change — bump MAJOR
- **Added** (new feature) — bump MINOR
- Only **Fixed** / **Security** — bump PATCH
- Only **Changed** (non-breaking) — bump MINOR
- **Deprecated** — bump MINOR

## Good vs bad entries

Good:
```markdown
### Added
- Support barcode scanning via camera to add items.

### Fixed
- Fix iPad TabView layout issue.
```

Bad:
```markdown
### Added
- feat: add barcode scanning (#123)
- fix typo in scanner view
- update dependencies
```

## File header template

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
```

## Version link format

```markdown
[unreleased]: https://github.com/owner/repo/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/owner/repo/compare/v1.1.0...v1.2.0
[1.0.0]: https://github.com/owner/repo/releases/tag/v1.0.0
```

## Notes

- Never delete existing changelog entries
- Only update the `[Unreleased]` block during development
- Entries should follow the project's primary language
- Entries are written for humans, not as raw git logs
