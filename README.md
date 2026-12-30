# xray-magic-builds

Automated builds of the Xray core from [vincentng295/Xray-core](https://github.com/vincentng295/Xray-core) (branch `huskydg/xhuskydg`), which adds SNI spoof fields (`spoof`, `spoofMethod`, `spoofCount`, `spoofTTL`) to TLS settings.

- A workflow runs daily and publishes a release when the fork's HEAD changes.
- Release tags: `v<xray-version>-magic.<short-sha>`.
- Assets: `xray-linux-amd64.zip`, `xray-linux-arm64.zip` (each contains one file named `xray`), and `SHA256SUMS`.

Used by Passwall2 (Check update for a custom Xray App Path). Xray-core is licensed under MPL-2.0.
