# Advent of Love

Four advent calendars, each deployed as its own Dokploy app on its own domain.

```
site/colby/index.html   Colby's calendar   (built by Dockerfile.colby)
site/caleb/index.html   Caleb's calendar   (built by Dockerfile.caleb)
site/benjie/index.html  Benjie's calendar  (built by Dockerfile.benjie, $200 total)
site/mila/index.html    Mila's calendar    (built by Dockerfile.mila, $100 + Fitbit)
nginx.conf              shared: no-cache HTML, gzip, /healthz
```

Each image serves its calendar at `/` on port 80.

## Deploy on Dokploy (Hostinger VPS)

### 1. DNS (Hostinger hPanel -> Domains -> DNS / Nameservers)
For each domain, add an **A record** pointing at the VPS IP
(hPanel -> VPS -> Overview shows the IP):

| Type | Name | Points to | TTL |
|------|------|-----------|-----|
| A    | `@` (or a subdomain like `colby`) | `<VPS IP>` | 3600 |

Remove any existing A/AAAA records for that same name that point elsewhere
(e.g. Hostinger's default parking page).

### 2. Dokploy: one Application per calendar
Create a project (e.g. "Christmas"), then add **one Application per calendar**:

| Setting | Colby app | Caleb app |
|---|---|---|
| Provider | GitHub, `cgaine/christmas` | GitHub, `cgaine/christmas` |
| Branch | `main` (or the working branch) | same |
| Build Type | Dockerfile | Dockerfile |
| Docker File | `Dockerfile.colby` | `Dockerfile.caleb` |
| Docker Context Path | `.` | `.` |
| Domain -> Host | Colby's domain | Caleb's domain |
| Domain -> Path / Container Port | `/` / `80` | `/` / `80` |
| Domain -> HTTPS | on, Let's Encrypt | on, Let's Encrypt |

Benjie's and Mila's apps are identical except Docker File `Dockerfile.benjie` / `Dockerfile.mila` (all lowercase) and their own domain.

Click **Deploy** on each. Optionally enable **Auto Deploy** so pushes redeploy.

### 3. Check
Visit each domain. Before Dec 1 the page shows "Opens December 1 — N days to go".
Preview every door with `https://<domain>/#dad-preview` (nothing is saved).

## Notes
- Progress is stored in the browser (localStorage), so each kid should use the same phone/browser all month.
- Local test: `docker build -f Dockerfile.colby -t colby . && docker run -p 8080:80 colby`
