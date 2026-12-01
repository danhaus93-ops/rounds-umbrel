# Rounds for Umbrel

The community app store for **Rounds**: daily AI study rounds with spaced repetition and verified, auto-pulled sources.

## Install

1. In umbrelOS, open **App Store**, tap **⋯**, then **Community App Stores**.
2. Paste `https://github.com/danhaus93-ops/rounds-umbrel` and tap **Add**.
3. Open the **Rounds** store and install **Rounds**.
4. Open Rounds and paste your Claude API key in **Settings**.
5. On iPhone: open Rounds in Safari at your Umbrel's Tailscale address (so it works away from home) → Share → **Add to Home Screen**. The home-screen app keeps its own login, so it asks for your Umbrel password the first time.

## Ship an update

1. Publish a release in the Rounds repo with a new tag, e.g. `v0.2.0`. **Build image** publishes `ghcr.io/danhaus93-ops/rounds:0.2.0` and puts its digest in the run summary.
2. Here, bump `version` (and `releaseNotes`) in `rounds-app/umbrel-app.yml`, and the image tag and digest in `rounds-app/docker-compose.yml`.
3. Push. Umbrel offers the update on its own.

Any change in this repo needs a `version` bump, even one that only touches `docker-compose.yml`. Otherwise Umbrel never offers it.
