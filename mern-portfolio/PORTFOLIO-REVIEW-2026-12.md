# Portfolio review — December 2026

This review applies a small, low-risk security and accessibility hardening pass across the five portfolio apps. Existing product flows, visual identity, demo accounts, deployment configuration, and production data are intentionally left unchanged.

## Changes in this branch

- **ShopFlow:** reviewed existing CSP, responsive breakpoints, reduced-motion support, and visible keyboard focus. No source change was necessary in this pass.
- **BookEase:** added a consistent visible keyboard-focus indicator for buttons, links, inputs, selects, and textareas.
- **ClientDesk:** extended the existing focus treatment to form controls, including fields whose normal focus styling previously suppressed the browser outline.
- **SupportPilot:** included links in the existing keyboard-focus treatment.
- **ServiceHub:** replaced the disabled Content Security Policy with a restrictive policy that permits the app's same-origin assets and the Google Fonts stylesheet/font hosts used by the UI. Added an integration assertion for the policy and included links in keyboard-focus styling.

## Verification status

- Source manifest in the supplied archive validated before edits.
- JavaScript syntax checks passed for every `.js` source and test file across all five projects (`node --check`).
- Full dependency installation, automated tests, and Vite production builds require `npm ci`; dependency installation could not complete in the current execution environment. These checks must be rerun in CI or a network-enabled development environment before merging/deploying.
- Vercel production deployments have not been changed by this branch. The repository's hosting notes say Git pushes do not automatically deploy until the Vercel Git integration is connected.

## Follow-up recommended

Run all five projects' `npm ci`, `npm test`, and `npm run build` commands; then perform authenticated browser smoke tests at desktop and mobile widths before merging or deploying.


## ShopFlow Vercel production audit

- The latest Vercel production build completed successfully and the Vite frontend build passed.
- The Vercel project has production environment-variable entries for `MONGODB_URI` and `JWT_SECRET`, but both are currently empty (values were not retrieved or exposed). The API bootstrap explicitly requires both; until they are configured, API requests are expected to return a controlled 503 response. Do not deploy this API as production-ready until valid credentials are set in Vercel.
- The Vercel project is not linked to a Git repository in its project metadata (`repo: null`), so commits to this GitHub branch will not automatically create Vercel previews. Manual deployment or repository linking must be configured by the account owner before preview/production verification.
- Pinned the ShopFlow package and lockfile Node engine to `24.x` to match the project's configured Node 24 runtime and avoid Vercel's observed major-version auto-upgrade warning.


## BookEase Vercel production audit

- Latest production deployment completed successfully; Vite transformed 29 modules and produced the frontend bundle. No production warning/error runtime logs were returned for the queried window.
- Vercel environment entries for `MONGODB_URI` and `JWT_SECRET` exist but have empty values. The API handler explicitly refuses to boot without a MongoDB URI and a JWT secret of at least 32 characters; booking, authentication, and other API-backed workflows therefore cannot be treated as live until the owner supplies valid production values.
- Pinned the BookEase package and lockfile Node engine to `24.x` to match the configured Node 24 runtime and prevent the auto-upgrade warning seen in its build logs.
- The Vercel project has no Git repository configured in project metadata (`repo: null`); GitHub branch commits do not automatically deploy previews. The changes remain isolated in the review branch.
- Automated integration tests have not yet been run against the production database. Keep production data and live deployment unchanged until the owner configures secrets and approves a test plan.


## ClientDesk Vercel production audit

- Latest production deployment completed successfully; Vite transformed 24 modules and produced the frontend bundle. No production warning/error runtime logs were returned for the queried window.
- Vercel environment entries for `MONGODB_URI` and `JWT_SECRET` exist but have empty values. The README and production architecture require MongoDB and a JWT secret; configure valid values before treating workspace registration, login, CRM writes, and CSV-backed workspace workflows as production-ready.
- Pinned the ClientDesk package and lockfile Node engine to `24.x` to match the configured Node 24 runtime and remove the automatic-major-upgrade warning source.
- Vercel project repository metadata is not linked to GitHub, so the review branch does not auto-deploy. Changes remain isolated from the current live production deployment.
- Full API integration tests and authenticated workspace-isolation smoke tests remain pending; no production records were modified.


## SupportPilot Vercel production audit

- Latest production deployment is marked READY. No production warning/error runtime logs were returned for the queried window.
- Vercel production environment entries for `MONGODB_URI` and `JWT_SECRET` exist but have empty values. Until valid values are supplied, the MongoDB-backed ticket, user, and workspace API cannot be considered production-ready.
- Pinned SupportPilot package and lockfile Node engine to `24.x` to match the configured runtime and avoid automatic major Node upgrades.
- Git repository is not linked in the Vercel project metadata; this review branch does not automatically deploy. Current production deployment remains unchanged.
- Automated ticket/auth integration tests and a browser smoke test remain pending.


## ServiceHub Vercel production audit

- Latest production deployment is marked READY. No production warning/error runtime logs were returned for the queried window.
- Vercel production environment entries for `MONGODB_URI` and `JWT_SECRET` exist but have empty values. The MongoDB-backed tutor, booking, messaging, and moderation workflows cannot be considered production-ready until valid values are supplied.
- Pinned ServiceHub package and lockfile Node engine to `24.x` to match the configured runtime and prevent automatic major Node upgrades.
- Git repository is not linked in Vercel project metadata; review branch commits do not automatically deploy. Existing production deployment remains unchanged.
- Automated marketplace/auth integration tests and browser smoke tests remain pending.


## Continuous integration added

- Added `.github/workflows/portfolio-checks.yml` to run a separate Node 24 job for each of the five apps.
- Each job runs `npm ci`, `npm test`, and `npm run build` on pushes to this review branch and pull requests targeting `portfolio-live` or `main`.
- CI result must be reviewed before the pull request is marked ready or merged. Production deployment remains untouched.


## MongoDB Atlas setup status — deferred by owner (2026-12-05)

- The owner has chosen to defer creating/configuring a MongoDB Atlas account for now.
- No Atlas cluster, database user, network access rule, connection URI, or database credential has been created or configured as part of this task.
- Keep the five applications' existing demo/local-data behavior and current production deployments unchanged. Do not claim cloud database persistence or production API readiness based only on the frontend CI build.
- Resume Atlas provisioning only when the owner asks to continue the database setup. Configure distinct databases and private Vercel environment variables per app; never commit secrets to Git.
