# SpeedMath Exercises — separate development prototype

This repository is a **SpeedMath exercises web/Capacitor development workspace** with its own history. It is not automatically the source of the released [SpeedMath Coach](https://github.com/cserranno85-jpg/SpeedMath-Coach) mobile app, and no publication or production reconciliation is implied.

The old README was a generic Google AI Studio export prompt. The checked-in `package.json` instead describes React/TypeScript/Vite, an Express server built with esbuild, `tsx` development serving, and Capacitor 8 packages for platform integration. Presence of those libraries does not establish configured services, valid native builds, or store compatibility.

## Local scripts

Using Node.js/npm compatible with the locked dependencies:

```bash
npm ci
npm run dev
npm run lint
npm run build
```

The source also defines `npm run start` for the built server and `cap:sync`, `cap:build:android` and `cap:build:ios` for development workflows. Native commands require their relevant toolchains, signing and product owner checks; **do not infer app-store readiness from a successful web build**.

## Ownership and release boundaries

- The current SpeedMath Coach application, package names, source-version gates, publication and privacy evidence are independently owned in its main repository and app-store providers.
- Do not copy or merge this prototype into that application without a scoped comparison of features, data contracts, privacy/permissions, SDK versions and a reviewed integration decision.
- Do not commit credentials, sign-in secrets, user activity records, unapproved tracking, or private store evidence. A Google GenAI dependency is not proof of active AI processing in the released app.

This README is descriptive source navigation only, not an approval to deploy, package, charge users, or modify store listings.

_Last documentation review: November 28, 2026; no source/SDK/provider changes._