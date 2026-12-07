# CLAUDE.md

This repo is far-north-tech's Claude Code plugin marketplace. It holds no plugin code: `.claude-plugin/marketplace.json`
lists plugins, each with a `github` source pointing at the plugin's own repository.

- The marketplace's name is `far-north-tech`, so plugins install as `<plugin>@far-north-tech`. Renaming it breaks
  every existing install and every project's `extraKnownMarketplaces` / `enabledPlugins`.
- Plugin repositories without a `plugin.json` (like `hardware-review-skill`) take their manifest from the entry here:
  `skills`, `commands`, `agents` and so on, as paths relative to the plugin repository's root. Keep those in step with
  the plugin repository's own `.claude-plugin/marketplace.json`.
- Keep the README's plugin table in step with `marketplace.json`.
- Check changes with `claude plugin validate . --strict`.
- `.github/workflows/ci.yml` validates the marketplace and installs every plugin listed from GitHub, so a plugin's
  repository must be public before its entry is merged. Actions are pinned to exact versions; Dependabot bumps them.
  The repository uses SHA-256 object names, so `actions/checkout` must be v6.0.3 or later.
