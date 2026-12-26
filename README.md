# bitwork.dk

The Bitwork homepage, and the guide to hosting apps under `bitwork.dk`.

## Hosting an app: two options

| | **Static** | **Firebase** |
|---|---|---|
| URL | `https://bitwork.dk/pages/<folder>/` | `https://bitwork.dk/host/<app>/` |
| Address bar | Changes to `hoeghen.github.io/apps/<folder>/` | Stays on `bitwork.dk` |
| Runs on | GitHub Pages | Firebase Hosting, behind a Cloudflare Worker |
| Code lives in | A folder in [`hoeghen/apps`](https://github.com/hoeghen/apps) | The app's own repo |
| Deploy | Push to `hoeghen/apps` | `npm run deploy:host` |
| Setup per app | None | Create a Firebase site and add config |
| Best for | Small pages with no build step | Built apps (Vite, React, …), PWAs, anything that should stay on `bitwork.dk` |
| Example | [Tissetabel](https://bitwork.dk/pages/tissetabel/) | [Gaucho](https://bitwork.dk/host/gaucho/) |

Both serve front-end files only: neither runs server code. Neither needs a DNS
or Cloudflare change when you add an app.

- [Option 1: Static](#option-1-static)
- [Option 2: Firebase](#option-2-firebase)
- [This homepage](#this-homepage)

## Option 1: Static

1. Add a folder with an `index.html` to [`hoeghen/apps`](https://github.com/hoeghen/apps).
   Use relative paths for its assets (`./style.css`).
2. Push to `main`.
3. Once GitHub Pages has published, open `https://bitwork.dk/pages/<folder>/`.

**How it works:** the Cloudflare Single Redirect rule `Pages folder redirects`
sends a `302` from `https://bitwork.dk/pages/<path>` to
`https://hoeghen.github.io/apps/<path>`, keeping nested paths and query strings.
Requests to `www.bitwork.dk` redirect through `bitwork.dk`, keeping the path.

## Option 2: Firebase

The `bitwork-host` Worker proxies `https://bitwork.dk/host/<app>/` to a
per-app Firebase Hosting site, so visitors stay on the Bitwork URL. Each app
keeps **its own GitHub repo** and deploys on its own. Adding an app needs **no
DNS or Cloudflare change**.

Live apps:

| App | URL | Repo |
|---|---|---|
| Gaucho | https://bitwork.dk/host/gaucho/ | [Bitwork-gaucho/Gaucho-frontend](https://github.com/Bitwork-gaucho/Gaucho-frontend) |

### How it is set up

```
Browser: https://bitwork.dk/host/todo/some/page
   │
   ▼
Cloudflare (bitwork.dk)
   └─ Worker "bitwork-host" on route  bitwork.dk/host*
        rule: /host/<app>/...  →  https://bitworkhost-<app>.web.app/...
   │
   ▼
Google Cloud project "bitworkhost"  (Firebase, free plan, billing off)
   └─ Firebase Hosting: one site per app
        ├─ bitworkhost-gaucho   ← deployed from the Gaucho-frontend repo
        ├─ bitworkhost-todo     ← deployed from the todo repo
        └─ ...
```

| Part | Where | Notes |
|---|---|---|
| Domain | Cloudflare, zone `bitwork.dk` | The record for `bitwork.dk` must stay **Proxied** (orange cloud), or the Worker does not run. |
| Router | Cloudflare Worker `bitwork-host`, route `bitwork.dk/host*` | Maps `/host/<app>/` to the Firebase site `bitworkhost-<app>` by naming rule. It is never edited when apps are added. `/host/<app>` redirects to `/host/<app>/`; unknown names give 404. Source: [`worker.js`](https://github.com/Bitwork-gaucho/Gaucho-frontend/blob/main/.claude/skills/bitwork-host/references/worker.js). |
| Hosting | Google Cloud / Firebase project `bitworkhost` | One Firebase Hosting site per app, named `bitworkhost-<app>`. Billing is off, so it can never cost money. |
| This homepage | GitHub Pages (this repo) | Untouched: the Worker only handles paths starting with `/host`. |

The app name becomes part of the URL and the site name: lowercase letters,
digits and hyphens, max 40 characters (e.g. `todo`, `time-log`).

### Adding a new app

Requirements: a static front-end whose build output is a folder of files
(Vite/React/Vue/Svelte, plain HTML, …). Firebase Hosting itself does not
provide a backend; any server code must run separately.

**1. Create the Firebase site** (once per app)

```bash
npx firebase-tools@latest hosting:sites:create bitworkhost-<app> --project bitworkhost
```

**2. Build the app for its subfolder.** It is served from `/host/<app>/`, so
every URL it builds must include that. Make the base a build setting so the
app still works at the root elsewhere. For Vite + React Router:

```js
// vite.config.js
export default defineConfig({
  base: process.env.BASE_PATH || '/',
  plugins: [react()],
})
```

```jsx
// App.jsx — router follows the base
<BrowserRouter basename={import.meta.env.BASE_URL.replace(/\/$/, '') || undefined}>
```

Then fix root-relative URLs in the code:

- images from `public/` written as `"/logo.png"` → `` `${import.meta.env.BASE_URL}logo.png` ``
- plain `<a href="/page">` links inside the app → `<Link to="/page">`
- URLs built from `window.location.origin + '/...'` → add `import.meta.env.BASE_URL`

Other tools: Create React App → `"homepage": "/host/<app>/"` in
`package.json`; Next.js static export → `basePath: '/host/<app>'`; plain HTML
→ use relative paths (`./style.css`).

**3. Add Firebase config to the app's repo**

`firebase.json` (set `site`, and `public` to the build folder):

```json
{
  "hosting": {
    "site": "bitworkhost-<app>",
    "public": "dist",
    "ignore": ["firebase.json", "**/.*"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }],
    "headers": [
      { "source": "/assets/**", "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }] },
      { "source": "**/*.@(html)", "headers": [{ "key": "Cache-Control", "value": "no-cache" }] }
    ]
  }
}
```

`.firebaserc`:

```json
{ "projects": { "default": "bitworkhost" } }
```

Add `.firebase/` to `.gitignore`, and these scripts to `package.json`:

```json
"build:host": "BASE_PATH=/host/<app>/ vite build",
"deploy:host": "npm run build:host && GOOGLE_CLOUD_QUOTA_PROJECT=bitworkhost npx -y firebase-tools@latest deploy --only hosting --project bitworkhost"
```

**4. Deploy**

```bash
npm run deploy:host
```

The app is live at `https://bitwork.dk/host/<app>/` straight away. Run the
same command for every update. Add the app to the table above.

### Signing in

Deploying needs a Google account with access to the `bitworkhost` project.

- **On your own computer:** run `npx firebase-tools@latest login` once.
- **In a Claude Code cloud session:** the
  [`bitwork-host` skill](https://github.com/Bitwork-gaucho/Gaucho-frontend/tree/main/.claude/skills/bitwork-host)
  signs in with a Google link and a pasted code, then does steps 1–4. Just
  ask Claude to "host this app on bitwork as `<app>`". Copy the skill folder
  into an app's `.claude/skills/` (or add it as a personal skill) to use it
  in that repo.

If another Firebase command says the API *requires a quota project*, put
`GOOGLE_CLOUD_QUOTA_PROJECT=bitworkhost` in front of it. `deploy:host` already does.

### Updating, rolling back and removing

- **Update:** `npm run deploy:host` from the app's repo.
- **Roll back:** Firebase console → project `bitworkhost` → Hosting → the
  app's site → release history → roll back.
- **List apps:**
  `npx firebase-tools@latest hosting:sites:list --project bitworkhost`
- **Remove an app** (takes it offline):

  ```bash
  npx firebase-tools@latest hosting:disable --site bitworkhost-<app> --project bitworkhost
  npx firebase-tools@latest hosting:sites:delete bitworkhost-<app> --project bitworkhost
  ```

### Limits and things to know

- **36 sites** per Firebase project (one is the unused default site
  `bitworkhost`).
- **Free plan, shared by all apps:** 10 GB stored and about 360 MB of traffic
  per day. Cloudflare Workers' free plan allows 100,000 requests per day.
- **No server code or paid Firebase features**: billing is off. An app that
  needs them should get its own Google Cloud project.
- **Apps share the `bitwork.dk` origin**, so they share cookies and browser
  storage. Don't keep private data or logins in browser storage of a hosted
  app without keeping that in mind.
- **The Worker must not be changed per app.** If `bitwork.dk/host/...` breaks
  while `bitworkhost-<app>.web.app` works, check that the Worker
  `bitwork-host` and route `bitwork.dk/host*` still exist in Cloudflare, and
  restore them from [`worker.js`](https://github.com/Bitwork-gaucho/Gaucho-frontend/blob/main/.claude/skills/bitwork-host/references/worker.js)
  if needed.

## This homepage

The homepage is plain HTML and CSS with no build step. GitHub Pages serves it
from this repo at the domain in `CNAME`. It is separate from both hosting options.

| File | What it is |
|---|---|
| `index.html`, `ydelser.html`, `om-os.html`, `kontakt.html` | The pages |
| `cv/index.html` | CV page |
| `_navigation.html`, `_footer.html` | Shared parts, loaded by each page with `fetch` |
| `styles.css`, `assets/` | Styling and images |
| `verify.py` | Takes a screenshot of each page with Playwright |

Preview locally (opening the files directly won't load the shared parts):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. With the server running, `python3 verify.py`
writes screenshots to `screenshots/`, which git ignores.
