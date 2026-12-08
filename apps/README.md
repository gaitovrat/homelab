# apps

Argo CD Applications, one file per component. The root app ([`root.yaml`](root.yaml)) syncs every `*.yaml` here, with prune and self-heal: add a file and the component is deployed, delete it and it's removed.

- **Argo CD manages itself** through [`argocd.yaml`](argocd.yaml), and `root` manages itself through `root.yaml`. The Ansible `argocd` role only uses them to bootstrap a new cluster (see [`ansible/README.md`](../ansible/README.md#argo-cd)).
- **One file per component:** chart (`repoURL` + `chart`), exact `targetRevision`, and values inline under `helm.valuesObject`. Renovate opens PRs to bump `targetRevision`; Argo CD syncs after merge.
- **No usable chart:** plain manifests in `manifests/<app>/`, with the Application's `path` pointing there (repo `https://github.com/gaitovrat/homelab.git`, `targetRevision: main`) and `CreateNamespace=true`. Manifests leave out `namespace`; the Application's destination sets it. Renovate bumps image tags there. Used by [`cloudflared.yaml`](cloudflared.yaml), whose chart can't take the token from a SealedSecret.
- **OCI charts:** `repoURL` without `oci://` (e.g. `ghcr.io/argoproj/argo-helm`) and the chart name in `chart`. Public registries need no repository secret.
- **Sync policy:** `automated` with `prune: true` and `selfHeal: true` on every app, so the cluster always matches `main`.
- **No `resources-finalizer`** on an Application unless deleting it should also delete its workloads.

## Reaching Argo CD

- **UI:** https://argocd.gaitovrat.dev, behind Cloudflare Access (you only, GitHub login; see [`terraform/cloudflare`](../terraform/cloudflare/README.md#access)). Then **Log in via Cloudflare Access**: Access is also Argo CD's OIDC provider, so it reuses the same session. RBAC gives `role:admin` to your Access user ID (the token's `sub`) and nothing to anyone else. The client secret is the SealedSecret in [`manifests/argocd-oidc`](../manifests/argocd-oidc), synced by [`argocd-oidc.yaml`](argocd-oidc.yaml). TLS ends at Cloudflare, so the server runs with `server.insecure` and Traefik routes plain HTTP to it.
- **CLI:** `argocd` from the dev shell, in core mode: it talks to the Kubernetes API over Tailscale with the repo's kubeconfig, so it skips Access and needs no Argo CD login. Point the context at the `argocd` namespace once (`kubens argocd`), then e.g. `argocd app list --core`, `argocd app sync <app> --core`, or `argocd admin dashboard` for the UI on localhost.

## Landing page

[`landing.yaml`](landing.yaml) → [`manifests/landing`](../manifests/landing): a static page at https://gaitovrat.dev with a card for every service, served by nginx (about 5 MB of RAM). It's public, with no Access login: it only lists links, and each app behind them has its own login. The page is [`index.html`](../manifests/landing/index.html); Kustomize turns it into a ConfigMap whose name changes with its content, so a merged edit rolls the pod. When you expose a new app, add a card there. The apex needs its own tunnel rule and DNS record (the `*.gaitovrat.dev` ones don't match it), both in [`terraform/cloudflare`](../terraform/cloudflare/main.tf).

## FileBrowser

[`filebrowser.yaml`](filebrowser.yaml) → [`manifests/filebrowser`](../manifests/filebrowser): FileBrowser Quantum at https://files.gaitovrat.dev, serving the USB HDD (`/mnt/disks/hdd1`, exFAT, uid 1000) with its database, index and thumbnails on a `local-path` volume.

- **Login:** Cloudflare Access only (you with GitHub, allowed emails with a PIN). FileBrowser takes the `Cf-Access-Authenticated-User-Email` header as the username and creates users on first visit; there are no passwords. Your email is `adminUsername`, so your account is admin on every login. It's a SealedSecret (`filebrowser-owner`) filled into the config at pod start; to change it, reseal: `printf %s <email> | kubectl create secret generic filebrowser-owner -n filebrowser --from-file=email=/dev/stdin --dry-run=client -o yaml | kubeseal --context homelab -o yaml > manifests/filebrowser/filebrowser-owner.sealed.yaml`.
- **Everyone who can sign in gets the whole disk** (view, download, upload, modify, delete, share); only you get admin settings.
- **Security:** FileBrowser trusts that header blindly. Through the tunnel, Cloudflare Access sets it; but anyone on the home LAN can reach Traefik directly with `Host: files.gaitovrat.dev` and a forged header, and become admin.
- **Disk missing:** the pod won't start unless `/srv/hdd1` is the exFAT HDD, so uploads never land on the SD card under an empty mount point.

## Git

[`git.yaml`](git.yaml) → [`manifests/git`](../manifests/git): plain git as storage, nothing else (no CI, no issues, no accounts). One pod, a few tens of MB of RAM when idle:

- **Push and pull over SSH:** OpenSSH with `git-shell` as the login shell ([`rockstorm/git-server`](https://github.com/rockstorm101/git-server-docker)). Port 2222 on the node through k3s ServiceLB, so it answers on the tailnet (`k3s-01.tailbc9346.ts.net`) and the home LAN (`k3s-01.local`), not through the Cloudflare Tunnel. User `git`, key only: the authorized keys are https://github.com/gaitovrat.keys, fetched at pod start (restart the pod after adding a key on GitHub). The host key (ed25519) is made on first start and kept on a `local-path` volume.
- **Repos:** bare repos on the USB HDD at `/mnt/disks/hdd1/git`, linked as `~/git` for the git user. exFAT works for bare repos (git detects no symlinks, no file modes, case-insensitive names), but two refs differing only in case collide. FileBrowser shows the folder too: handy for a look, but anyone with FileBrowser access can change it.
- **Browse:** gitweb (git's built-in web UI, [`rockstorm/gitweb`](https://github.com/rockstorm101/gitweb-docker)) at https://git.gaitovrat.dev, read-only, behind Cloudflare Access (you only). No HTTP clones.

Client setup, once, in `~/.ssh/config`:

```
Host homelab-git
  HostName k3s-01.tailbc9346.ts.net   # or k3s-01.local at home
  Port 2222
  User git
```

Then:

```sh
ssh homelab-git git-init --bare git/notes.git      # new repo
git remote add homelab homelab-git:git/notes.git   # existing local repo
git push homelab main
git clone homelab-git:git/notes.git
ssh homelab-git                                    # git-shell: help, ls, mkdir, rm, git-init
```

gitweb shows a repo's description from its `description` file; `ssh homelab-git` then `vi git/notes.git/description` to set it.

## Monitoring

Everything in the `monitoring` namespace, about 300 MB of RAM in all:

- [`victoria-metrics.yaml`](victoria-metrics.yaml): VictoriaMetrics single node, scraping every 30 s and keeping 30 days on a 4 Gi `local-path` volume (SD card). It scrapes node-exporter, kube-state-metrics and the kubelet (cAdvisor for containers, volume stats for PVCs); the scrape config is inline, so a new target is a new entry there. Not the full kubelet or apiserver `/metrics`: in k3s each carries every component's metrics. Query it directly with `kubectl --context homelab -n monitoring port-forward svc/victoria-metrics 8428`, then http://localhost:8428/vmui (and `/targets` for scrape status).
- [`node-exporter.yaml`](node-exporter.yaml): host metrics, including SoC temperature (`node_hwmon_temp_celsius`, `node_thermal_zone_temp`). Host network, listening on the tailnet IP only.
- [`kube-state-metrics.yaml`](kube-state-metrics.yaml): object state (pods, deployments, PVCs, restarts).
- [`grafana.yaml`](grafana.yaml): Grafana at https://stats.gaitovrat.dev. Anonymous Viewer for everyone who gets past Cloudflare Access, no login form and no admin user, so nothing in the UI can be changed: the data source and dashboards are provisioned from that file (dashboards downloaded at pod start from pinned GitHub refs), and nothing is stored. To add a dashboard, add its JSON URL under `dashboards`, or inline JSON under `json:` for an own one like *Pi temperature* (SoC temperature against the 80 °C throttling point, and CPU clock). On the home LAN, anyone can reach it through Traefik with `Host: stats.gaitovrat.dev` and see the dashboards (read-only).
