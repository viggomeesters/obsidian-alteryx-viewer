# Contributing

Thanks for helping improve Alteryx Viewer.

## Development

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

For manual testing, copy or symlink the repository into `.obsidian/plugins/alteryx-viewer/` in a test vault, reload the app, and open synthetic `.yxmd` or `.yxzp` files.

## Scope guard

- Keep the plugin inspect-only.
- Do not add workflow execution, generation, conversion, validation save-back, shell commands, network calls, clipboard calls, or dynamic code execution.
- Do not commit real client workflows or private fixtures.
- Preserve parser fixture coverage for metadata, tools, connections, paths, formulas, containers, unknown tools, broken connections, malformed XML, and package listing.
