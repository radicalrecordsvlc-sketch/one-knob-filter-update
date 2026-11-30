# ONE KNOB FILTER — update channel

This public repository contains **release metadata and built installer assets only**. The product source remains in the private [one-knob-filter](https://github.com/radicalrecordsvlc-sketch/one-knob-filter) repository.

The plugin checks `latest.json` over HTTPS. A release is accepted only when the detached RSA/SHA-256 manifest signature verifies against the public key embedded in the plugin; the downloaded installer is also checked against its SHA-256 digest. No GitHub owner token is used by the plugin.

## Release publication

The source repository's protected release workflow builds VST3 + Standalone + installer, signs the manifest with the private Actions secret, and publishes the installer as an asset here. The workflow needs a narrowly scoped `UPDATES_REPO_TOKEN` secret with write access to this repository. Never commit that token or the signing private key.

Until a signed installer release is published, `latest.json` has `available: false` and clients will report that no update is available.
