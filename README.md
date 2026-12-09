# ModX 2.0

## Run locally

1. Open this folder in VS Code.
2. In Terminal, run `npm install` if packages have changed.
3. Ensure `.env.local` has `MONGODB_URI`, `BETTER_AUTH_SECRET` and `BETTER_AUTH_URL`. Keep this file private; `.env.local` is ignored by Git.
4. Create the first owner account once with `npm run cms:create-admin -- --email you@example.com --name "Your Name"`. It asks for a password without displaying it. This setup command stops if a CMS account already exists.
5. Run `npm run dev` and open [http://localhost:3000](http://localhost:3000).
6. Sign in at [http://localhost:3000/cms-login](http://localhost:3000/cms-login).

## Project files

- Homepage copy and layout: `src/content/homepage.html`
- Styling and CSS motion: `src/app/globals.css`
- Homepage images: `public/modexa/img/`
- Full report, original export and walkthrough: `reference/Modexa-2.0/`
- CMS admin pages and actions: `src/app/admin/`
- CMS authentication: `src/lib/auth.ts`
- CMS content model and MongoDB access: `src/lib/cms-content.ts`
- Private MongoDB URI and auth secret: `.env.local` (Git ignored)

## CMS access

- Public account signup is disabled. The first account is created locally by the one-time setup command above.
- Admins can invite other admins or Editors from **Access & users**. Editors can manage content; only Admins can manage CMS accounts.
- Content can be saved as a draft or published. Published pages use `/<slug>`, services use `/services/<slug>`, and case studies use `/case-studies/<slug>`.
- The CMS stores page copy and SEO fields in MongoDB. Images are referenced by HTTPS URL; use a media provider for uploads later.

## Checks

- `npm run lint`
- `npm run build`
