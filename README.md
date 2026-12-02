# ONE KNOB FILTER — public update channel

This repository contains **release metadata and built Windows installers only**. The plugin source remains in the private [one-knob-filter](https://github.com/radicalrecordsvlc-sketch/one-knob-filter) repository.

## Client behavior

On plugin UI startup, the Windows client checks `latest.json` on a background thread. If a newer version exists, it downloads the installer into the current user's AppData folder and verifies the installer SHA-256 against the manifest. It never performs network work on the audio thread and does not replace a VST3 bundle while a DAW may have it loaded.

The user then chooses **INSTALL**. Windows asks for administrator approval and opens the normal setup UI. Close FL Studio and other DAWs before pressing Install; run Manage Plugins only if FL Studio does not discover the updated VST3 after restart. This is an interactive updater, not a silent in-process update.

## Publishing a release

The private source repository contains `.github/workflows/publish-update.yml`. To publish, update the CMake project version and installer metadata together, commit the changes, then push a matching tag such as `v5.65.0`. The workflow builds VST3 + Standalone, packages the setup EXE, creates a release here, computes SHA-256 and updates `latest.json`.

Add a fine-grained personal access token as the **Actions secret** `UPDATES_REPO_TOKEN` in the private source repository. Limit it to this repository and grant only **Contents: read and write**. Never store the token in source, the public repo, the plugin binary, or the manifest. Rotate any token previously pasted into chat.

## Initial state and trust

Aviso de seguridad: el manifiesto `latest.json` todavía no está firmado criptográficamente y el instalador todavía no tiene firma Authenticode; por ahora solo hay HTTPS y verificación SHA-256.

`latest.json` starts with `available: false`; no installer is published yet. The workflow verifies package integrity with SHA-256 over HTTPS. **Authenticode installer signing and signed-manifest verification are not configured yet.** Before commercial distribution, add a code-signing certificate and a detached manifest signature so clients can authenticate the publisher independently of GitHub account access.
