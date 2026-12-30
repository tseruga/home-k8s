# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A personal home Kubernetes cluster managed via **Flux CD** (GitOps). Changes pushed to `main` are automatically reconciled by Flux every 1-5 minutes. The repo contains:
- Helm chart definitions (custom + wrappers) in `charts/`
- Cluster state declarations in `clusters/home-server/` (one subdirectory per namespace)
- Infrastructure primitives (PVs/PVCs) in `infra/`
- One custom application with source code: `plex-movie-randomizer/`

## Deployment Model

**No manual `kubectl apply` is needed.** Merging to `main` triggers Flux to apply changes. HelmRelease files follow the naming convention `*-hr.yaml`.

To manually force reconciliation:
```bash
flux reconcile source git flux-system
flux reconcile kustomization flux-system
```

## plex-movie-randomizer (SvelteKit App)

```bash
cd plex-movie-randomizer
npm install
npm run dev          # Dev server with HMR
npm run build        # Static site → build/
npm run check        # Type-check with svelte-check
./build.sh           # Build Docker image and run test on localhost:8080
```

Deployed as a static site (SvelteKit adapter-static) served by nginx. No backend — all Plex API calls are client-side.

## Architecture

### Namespaces & Services

| Namespace | Key Services |
|-----------|-------------|
| `media` | Plex (192.168.68.210), Radarr, Sonarr, Jackett, Bazarr, Seerr (Overseerr successor; release/host still named overseerr), Mealie, Tautulli, Maintainerr (192.168.68.213:6246, rule-based library cleanup; maintainerr-trickle CronJob feeds M1 ~10 movies/day), radarr-watchlist-4k CronJob (Plex watchlist movies -> 4K profile), ErsatzTV (192.168.68.223), plex-meta-manager, plex-movie-randomizer |
| `home` | Home Assistant (hostNetwork, 192.168.68.200:8123), Zigbee2MQTT (192.168.68.226), Z-Wave JS UI (192.168.68.227), Mosquitto, Matter Server (hostNetwork, localhost:5580) |
| `downloads` | qBittorrent (192.168.68.220:8080) behind a gluetun sidecar → AirVPN WireGuard (forwarded port), qbit-manage (tag-only, tags torrents by tracker), Cleanuparr (192.168.68.224:11011, removes/blocklists stuck downloads), autobrr (192.168.68.214:7474, CZTeam/DigitalCore freeleech racing into qBit category `racing`), qbit-racing-forcer (force-starts `racing` torrents so they skip the queue), cross-seed (hard links library files matching CZTeam/DigitalCore releases into `/Data/Downloads/cross-seed`, qBit category `cross-seed-link`) |
| `photos` | Immich (192.168.68.218:2283, photos.tseruga.com; phone photo/video backup; library on NAS at `/mnt/nas/Data/Immich`, its own Postgres + Valkey pods; immich-offsite-* CronJobs copy originals nightly to S3 Glacier Deep Archive and the DB dump weekly to S3 Standard, bucket/keys in `immich-s3` Secret) |
| `tailscale` | Tailscale subnet router (plain container, not the operator: k8s 1.24), node `home-k8s` advertising 192.168.68.0/22 so tailnet devices reach the LAN (e.g. HA at 192.168.68.200:8123) remotely; auth key in `tailscale-auth` Secret, node state in `tailscale-state` |
| `networking` | ingress-nginx, cert-manager (Let's Encrypt), CNPG |
| `assetto` | Assetto Server Manager |
| `factorio` | Factorio server |
| `pihole` | Pi-hole DNS |
| `vote` | ranked-choice-vote |

### Storage

Static PVs in `infra/` mount NAS paths from the host node:
- Movies: `/mnt/nas/Data/Movies` (1000Gi)
- TV: `/mnt/nas/Data/TV Shows`
- Downloads: `/mnt/nas/Downloads`
- Immich library: `/mnt/nas/Data/Immich` (`infra/nas-immich-pv.yaml`, applied by hand)

Storage class is `manual` (no dynamic provisioning).

### Custom Charts

`charts/` contains Helm charts for apps without good upstream charts:
- `plex-movie-randomizer/` — wraps the custom Docker image
- `ersatztv/` — wraps ErsatzTV with k8s-at-home/common dependency
- `plex-meta-manager/` — Plex metadata automation
- `ranked-choice-vote/` — custom voting app
- `assetto-server-manager/` — racing server management

### Flux CD Structure

- `clusters/home-server/flux-system/` — Flux bootstrap files; source points to `git@github.com:tseruga/home-k8s`
- Each namespace directory contains HelmRepository and HelmRelease manifests
- `clusters/home-server/networking/kustomization.yaml` gates cert-manager/ingress ordering

## Key Patterns

- HelmRelease files are named `*-hr.yaml`
- LoadBalancer services use manually assigned IPs in the 192.168.68.x range (Deco /22; keep .200-.255 out of DHCP)
- All services should include liveness/readiness probes
- Secrets live in `infra/secrets/` (not committed)

## Seeding policy

Set in app UIs/APIs (not in git); keep these in sync when changing them:

| Torrents | Seed goal | Set in / removed by |
|----------|-----------|---------------------|
| Public (Radarr/Sonarr grabs) | 0 min: stop once complete | Prowlarr indexer seed time -> arrs remove after import |
| CZTeam / DigitalCore (arr grabs) | ratio 2 after 5 days, or 15 days | Prowlarr seed time 15 d; Cleanuparr rule (categories `radarr`/`tv-sonarr`, trackers `czteam.me`/`digitalcore.club`) |
| SkTorrent (arr grabs) | ratio 2 or 15 days | Prowlarr seed ratio/time -> arrs remove |
| `racing` (autobrr) | ratio 3 after 5 days, or 15 days | Cleanuparr rule; autobrr actions set no qBit limits |
| `cross-seed-link` tagged `racing.cross-seed` | same as racing | Cleanuparr rule |
| other `cross-seed-link` | indefinite | nothing |
