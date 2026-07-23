# WorkPulse Desktop — Releases

This repository hosts the published release artifacts (installers + auto-update
metadata: latest.yml / latest-mac.yml) for the WorkPulse desktop tracker.

Builds are produced by CI in the WorkPulse-SRV-1.0 repo on `desktop-v*` tags and
published here by electron-builder. The desktop app's auto-updater
(electron-updater) reads the latest *published* release from this repo, so each
release must be published (not left as a draft) for auto-update to see it.
