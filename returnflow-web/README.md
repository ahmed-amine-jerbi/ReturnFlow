# returnflow-web

The ReturnFlow front end: one responsive React app for desktop and phone, installable as a PWA. What you see depends on your role:

- customers file a return and claim, follow its progress and can ask for a human review
- agents get the review queue, with the AI's category, a risk meter and its reasons, and approve or reject
- managers and admins get the KPI dashboard (D1, D7 and lifetime, a recap, AI vs human charts, the backlog)

The UI is in English, French and German. It starts in the browser's language and remembers the one you pick.

## Run

```bash
npm install
npm run dev        # http://localhost:5173, forwards /api to http://localhost:5080
npm run build      # type-checks, then builds to dist/
```

Set `API_URL` to point the dev proxy at another API. In Docker, nginx serves the build and forwards `/api` to the API container, so the app and the API share one origin and there's no CORS to set up.

For a temporary Cloudflare Tunnel, run `npm run build` and then `npm run preview` (port 4173). The preview server accepts `*.trycloudflare.com` hosts and still blocks other unknown ones.

Lint and formatting use Biome: `npm run lint` checks, `npm run format` fixes, and CI runs `npx biome ci .`.

## Structure

- `src/pages`: one file per screen
- `src/components`: the shared UI kit, risk meter, AI insight card and claim timeline
- `src/lib`: API client, auth, shared types, translations, formatting and claim labels

The service worker in `public/sw.js` caches nothing on purpose. It's only there to make the app installable, so claims and KPIs are always fresh.
