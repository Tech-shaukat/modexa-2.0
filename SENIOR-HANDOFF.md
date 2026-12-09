# Modexa 2.0 — Senior Handoff

This archive contains the current Next.js website/CMS source, runtime images, and the approved homepage design, motion, colour, and preview references.

## Run locally
1. Install Node.js (LTS).
2. Copy .env.example to .env.local and add your own MongoDB URI and authentication secret. Live credentials are intentionally not included.
3. Run npm install, then npm run dev.
4. Open http://localhost:3000. Use npm run cms:create-admin -- --email you@example.com --name "Your Name" to create the first CMS admin.

## Package contents
- src/: homepage, CMS, authentication, content routes and database helpers.
- public/modexa/img/: site images.
- reference/Modexa-2.0/docs/ and previews/: design and motion reference material.

Generated .next, node_modules, tsconfig.tsbuildinfo, .git, and .env.local are excluded. Reference-only archived server files and the old static site are excluded.
