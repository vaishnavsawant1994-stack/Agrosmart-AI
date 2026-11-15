# Agrosmart AI — Project Handbook

> **Repository:** [vaishnavsawant1994-stack/Agrosmart-AI](https://github.com/vaishnavsawant1994-stack/Agrosmart-AI)  
> **Documentation review:** 15 November 2026 · **Scope:** checked-in source and existing documentation, not a fresh end-to-end certification.

## 1. Purpose and intended audience

**Goal:** Farmer-facing agricultural application UI with basic identity, profile and dashboard experiences.

**Who this serves:** Farmers and agriculture-platform developers.

## 2. Product features and expected journeys

1. Farmer login and profile navigation.
2. Dashboard routes and reusable frontend components.
3. Local-session behavior and integration entry point for farmer-login API.

These are described product areas or repository-supported development paths. See the status and limitations below before claiming live feature completeness.

## 3. Technical architecture and project structure

React/Vite JavaScript app with `src/` and `public/`. Manifest also lists Express, Mongoose and PostgreSQL drivers, but dependencies do not establish a deployed backend. The inspected UI references `http://localhost:5000/api/farmer/login`.

## 4. Implementation maturity and evidence

Frontend application exists. Backend availability, trusted authentication, database persistence, AI crop advice and deployment have not been qualified within this checkout.

**Evidence level:** Repository source, current README and available manifest/structure were inspected. No new unit-test run, database migration, browser acceptance, security penetration test, CI re-run or live deployment is implied by this document. Treat older gate reports as date- and commit-specific records.

## 5. Installation, development and validation

`npm install`, `npm run dev`; `npm run build` and `npm run lint` are available. The farmer-login API must be provided separately for a real login journey.

Recheck exact commands, package versions and environment variables against the current source. Use disposable credentials and isolated local/test data; never run destructive migrations or seed scripts against an unknown database.

## 6. Security, data and operational boundaries

- A localStorage flag is not an authentication boundary.
- Agronomy recommendations require sources, region/crop assumptions and expert verification.
- Do not store real farmer identifiers until privacy and server-side controls are implemented.

For production use additionally verify access control, errors, secrets, backup/recovery, monitoring and relevant legal/privacy responsibilities.

## 7. Recommended next milestones

1. Specify farmer data and permissions.
2. Implement/qualify server-side login and persistence.
3. Introduce source-linked localized guidance.
4. Test mobile flows and rural connectivity.

## 8. Source documents and change policy

- [`README.md`](../README.md)
- [`package.json`](../package.json)
- [`src/`](../src/)

This handbook supplements rather than replaces authoritative specs, security rules and exact-SHA qualification. Update it whenever the application architecture, deployment status, feature contract or project ownership changes.
