# BIHS Manager — Demo

Static, interactive mockup of **BIHS Manager**, the institutional management platform proposed for the
Bhaktivedanta Institute for Higher Studies (BIHS). All people, amounts and projects are fictional.

| Path | What |
|---|---|
| `/` | Demo app: dashboard, projects, people, finances, inventory, accreditation. EN/ES toggle and a "Viewing as" role switch. |
| `/deck/` | Proposal presentation (EN/ES). Arrow keys or click to navigate, `f` for fullscreen. |

Useful URL params: `?lang=es`, `?role=admin|collab`, and hashes such as `#projects/p6` or `#person/u3`.

## Stack

No build step. Plain HTML, CSS and JS in `public/`, with Chart.js 4.4.1 from jsDelivr and Google Fonts.
`noindex` via meta tag, `_headers` and `robots.txt`.

## Run locally

```sh
python3 -m http.server 8765 -d public   # http://localhost:8765
```

## Deploy (Cloudflare Workers, static assets)

`wrangler.jsonc` serves `./public` with no Worker code.
In the Cloudflare dashboard: **Workers & Pages → Create → Import a repository → bihs-manager-demo**.
Leave the build command empty and keep the deploy command as `npx wrangler deploy`. Every push to `main`
deploys to `https://bihs-manager-demo.<subdomain>.workers.dev`.
