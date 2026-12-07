# far-north-tech Claude plugins

The organization's Claude Code plugin marketplace: one place to find and install far-north-tech's plugins. Each
plugin lives in its own repository; this one only lists them, in
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

## Install

Add the marketplace once, then install plugins from it:

```sh
claude plugin marketplace add far-north-tech/plugin-marketplace
claude plugin install hardware-skills@far-north-tech
```

(or `/plugin marketplace add far-north-tech/plugin-marketplace` and `/plugin install hardware-skills@far-north-tech` in a
session). `claude plugin marketplace update far-north-tech` fetches the latest list.

To have a project offer the marketplace and its plugins to everyone who opens it, add to the project's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "far-north-tech": {
      "source": { "source": "github", "repo": "far-north-tech/plugin-marketplace" }
    }
  },
  "enabledPlugins": {
    "hardware-skills@far-north-tech": true
  }
}
```

## Plugins

| Plugin | What it does | Repository |
| :--- | :--- | :--- |
| `hardware-skills` | Hardware design skills. `pcba-review` reviews a KiCad PCB / PCBA and its JLCPCB order files before ordering (check, review, audit), and checks the fab's returned CAM files. | [hardware-skills](https://github.com/far-north-tech/hardware-skills) |

## Adding a plugin

1. Make the plugin's repository public, with its own README, license, CI and `.claude-plugin/plugin.json` (the
   plugin's manifest: name, description, license, keywords and its components, such as `"skills": ["./my-skill"]`).
2. Add an entry to `plugins` in `.claude-plugin/marketplace.json`: the plugin's name, a `github` source for the
   repository, a one-line description for the listing and a category. Everything else comes from `plugin.json`.
3. Add a row to the table above.
4. Check it: `claude plugin validate . --strict`. CI runs the same check and installs every plugin listed.

An entry follows the plugin repository's default branch. To pin a release, add `"ref": "<tag>"` (or `"sha"`) to its
`source`.

## Security

Report a security problem privately, as described in [SECURITY.md](SECURITY.md).

## License

Copyright (C) 2026 simonsben

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version. It is distributed WITHOUT ANY WARRANTY; see [LICENSE](LICENSE) for the full terms.
