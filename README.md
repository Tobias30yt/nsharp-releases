# N# Development Kit releases

N# is proprietary software. Installing the MSI or using the portable kit is
subject to the included license. Source code is available for inspection only;
modification and redistribution are not licensed, except where applicable law
does not allow that restriction.

This public repository hosts the Windows installer and portable N# Development
Kit release assets. Source code and release automation live in
[`Tobias30yt/nsharp`](https://github.com/Tobias30yt/nsharp).

For a normal setup, download `NSharp-Setup-<version>.msi` from the latest
release. The small per-user installer downloads the matching SDK archive,
verifies its SHA-256 checksum, adds the SDK `bin` folder to the current user's
PATH, and lets you optionally install the N# VS Code extension.

The portable ZIP can also be installed manually. Download it with the matching
`.sha256` file and verify the checksum before extracting it.

Create or publish a release here with the portable SDK ZIP and checksum. The
GitHub Actions workflow builds the MSI from the public installer source and
attaches it to that release. It can also be started manually. Publishing uses
this repository's built-in GitHub Actions token; no extra token is needed.
Releases contain the MSI, portable ZIP, and checksum.
