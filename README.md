# Glance for TerraMaster TOS

Glance is a lightweight self-hosted dashboard. This repository contains the offline TerraMaster packaging description only; no TerraMaster submission has been made.

- Upstream: https://github.com/glanceapp/glance
- Docker image: `glanceapp/glance:v0.8.8`
- License: AGPL-3.0
- Architectures: `linux/amd64`, `linux/arm64`
- App IDs: `glance-extra-tnas`, `glance-extra-tnas-arm64`
- Container port: `8080`; example host port: `35556`
- Persistent configuration: `./config:/app/config`

The included configuration is a minimal public-feed dashboard. Do not add tokens, passwords, or private URLs to this repository.
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- Package version: `1.0.2`
