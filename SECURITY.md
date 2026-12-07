# Security policy

Please report security problems privately, not in a public issue: use **Report a vulnerability** on the repository's
[Security tab](https://github.com/far-north-tech/plugin-marketplace/security/advisories/new). Include what you found,
how to reproduce it and what it affects.

This repository holds no plugin code: it lists plugins kept in their own repositories, and Claude Code installs them
from there. Problems in scope include an entry that installs something other than the plugin it names (a wrong,
renamed or taken-over repository, or a source that resolves somewhere unexpected) and anything in this repository's CI
that could change what is listed.

A problem in a plugin itself goes to that plugin's repository, as its own `SECURITY.md` describes: for
`hardware-review`, [far-north-tech/hardware-skills](https://github.com/far-north-tech/hardware-skills).

Only the latest commit on `main` is supported.
