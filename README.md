# Advent of Love

Static advent-calendar pages served by nginx in Docker, set up for Dokploy.

```
site/
  index.html          landing page with links to each calendar
  colby/index.html    Colby's calendar  ->  https://<your-domain>/colby/
Dockerfile            nginx:alpine image serving site/
nginx.conf            no-cache HTML, gzip, /healthz
```

To add a page, create `site/<name>/index.html` and add a link in `site/index.html`.

## Deploy on Dokploy (Hostinger VPS)

1. In Dokploy: **Projects → Create Project**, then **Create Service → Application**.
2. **Provider:** GitHub, repo `cgaine/christmas`, branch of your choice (e.g. `main`).
3. **Build Type:** `Dockerfile` (path `Dockerfile`, context `.`).
4. **Domains:** add your domain, **Container Port `80`**, enable HTTPS (Let's Encrypt).
   Point the domain's DNS A record at the VPS IP in Hostinger's DNS panel first.
5. Click **Deploy**. Turn on **Auto Deploy** to redeploy on every push.

## Notes

- Progress is saved in each visitor's browser (localStorage), so the calendar
  should be opened on the same phone/browser each day.
- Dad preview: open `/colby/#dad-preview` or tap the title 5 times. Nothing is saved in preview.
- Test locally: `docker build -t advent . && docker run -p 8080:80 advent`, then open http://localhost:8080/colby/
