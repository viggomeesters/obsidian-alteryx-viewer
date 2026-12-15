# Changelog

## [0.1.3] - 2026-12-15

- The source view, tool ids and the workflow entry in a package take their colours from the theme (Obsidian's `--code-*` variables and the accent colour) instead of fixed colours, so they follow the theme and light/dark.

## 0.1.2 - 2026-11-16

- Adapt compact layouts to viewer pane width while retaining the existing viewport fallback.
- Verify behavior on Obsidian 1.15.1 using isolated synthetic fixtures.

## 0.1.1 - 2026-10-25

- Cross-platform production build.


All notable changes to Alteryx Viewer are documented here.

## 0.1.0

- Add read-only `.yxmd` workflow inspection.
- Add `.yxzp` package listing with contained workflow highlighting.
- Add workflow metadata, tool list, connection list, path extraction, formula extraction, source view, search, refresh, and warnings.
- Add synthetic fixtures for mini workflows, formulas, containers, broken connections, unknown tools, and package listing.
- Add parser, smoke, build, type, and security checks for inspect-only scope.
