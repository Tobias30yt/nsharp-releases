# N# Development Kit releases

This public repository hosts the Windows installer and portable N# Development
Kit release assets. Source code and release automation live in
[`Tobias30yt/nsharp`](https://github.com/Tobias30yt/nsharp).

For a normal setup, download `NSharp-Setup-<version>.msi` from the latest
release. The small per-user installer downloads the matching SDK archive,
verifies its SHA-256 checksum, adds the SDK `bin` folder to the current user's
PATH, and lets you optionally install the N# VS Code extension.

The portable ZIP can also be installed manually. Download it with the matching
`.sha256` file and verify the checksum before extracting it.

The workflow in this repository checks the public SDK source hourly for a new
tag matching its `VERSION` and can also be started manually with an exact tag.
It publishes releases here using this repository's built-in GitHub Actions
token. No extra token is needed. Releases contain the MSI, portable ZIP, and
checksum.
