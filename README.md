# HELYSYS Health Consultancy Website

## Run locally

Use Node.js 22.23.4 or later. In VS Code, open this project folder and create a
new integrated terminal so its workspace settings add the bundled Node.js tools
to `PATH`.

```powershell
npm run dev
```

If `npm` is not recognized, close the existing terminal and create a new one
after opening the project folder in VS Code. As a direct PowerShell fallback
from this folder, run:

```powershell
$env:Path = (Resolve-Path "..\.tools\node-v22.23.4-win-x64").Path + ";" + $env:Path
npm run dev
```

## Commands

| Command | Action |
| --- | --- |
| `npm run dev` | Start the local server at `http://localhost:4321/Helysys-Consulting/` |
| `npm run build` | Build the production site into `dist/` |
| `npm run preview` | Preview the production build locally |

## Pages

The site uses a concise homepage with separate pages for detailed information:

- `/` — Home
- `/about/` — About HELYSYS
- `/leadership/` — Founder profiles and experience
- `/services/` — Service descriptions
- `/who-we-serve/` — Client and partner audiences
- `/how-we-work/` — HELYSYS's working approach
- `/contact/` — Contact details and enquiry form

The shared layout provides navigation, page metadata and the site footer. On
GitHub Pages, these routes are published under `/Helysys-Consulting/`.

## Enquiry form

The form uses a Formspree form ID when `PUBLIC_FORMSPREE_FORM_ID` is set in
`.env` locally or in the hosting environment. Copy `.env.example` and replace
the placeholder with the form ID from the Formspree dashboard. The ID is public
and is used in the browser; do not add a private API key to this site.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Until the ID is configured, the form explicitly falls back to a prefilled email
draft. Verify the Formspree recipient and publish an appropriate privacy notice
before enabling direct submissions in production.

## Deploy to GitHub Pages

The `main` branch deploys automatically to
`https://darennesh.github.io/Helysys-Consulting/` via GitHub Actions. In the
repository settings, select **Settings → Pages → Build and deployment → GitHub
Actions** and add `PUBLIC_FORMSPREE_FORM_ID` as a repository Actions variable
with the public Formspree form ID. The repository must have GitHub Pages enabled
for its visibility and plan.
