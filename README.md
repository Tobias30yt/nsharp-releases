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

The GitHub Actions workflow in the `nsharp` source repository publishes release
assets here when a `v<version>` tag matching the `VERSION` file is pushed.
Releases contain the MSI, portable ZIP, and checksum.
