# far-north-tech Claude plugins

The organization's Claude Code plugin marketplace: one place to find and install far-north-tech's plugins. Each
plugin lives in its own repository; this one only lists them, in
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

## Install

Add the marketplace once, then install plugins from it:

```sh
claude plugin marketplace add far-north-tech/claude-plugins
claude plugin install hardware-review@far-north-tech
```

(or `/plugin marketplace add far-north-tech/claude-plugins` and `/plugin install hardware-review@far-north-tech` in a
session). `claude plugin marketplace update far-north-tech` fetches the latest list.

To have a project offer the marketplace and its plugins to everyone who opens it, add to the project's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "far-north-tech": {
      "source": { "source": "github", "repo": "far-north-tech/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "hardware-review@far-north-tech": true
  }
}
```

## Plugins

| Plugin | What it does | Repository |
| :--- | :--- | :--- |
| `hardware-review` | Reviews a KiCad PCB / PCBA and its JLCPCB order files before ordering (check, review, audit), and checks the fab's returned CAM files. | [hardware-review-skill](https://github.com/far-north-tech/hardware-review-skill) |

## Adding a plugin

1. Make the plugin's repository public, with its own README, license and CI.
2. Add an entry to `plugins` in `.claude-plugin/marketplace.json`, with a `github` source for the repository. If the
   repository has no `.claude-plugin/plugin.json`, the entry is the plugin's manifest: list its components (for
   example `"skills": ["./my-skill"]`, relative to the repository's root).
3. Add a row to the table above.
4. Check it: `claude plugin validate . --strict`. CI runs the same check and installs every plugin listed.

An entry follows the plugin repository's default branch. To pin a release, add `"ref": "<tag>"` (or `"sha"`) to its
`source`.
