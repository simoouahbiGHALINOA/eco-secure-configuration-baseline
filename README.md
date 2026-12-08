# ECO-SYS Secure Configuration Baseline

> A local starter for Secure Configuration Baseline in ECO-SYS integration.

## What this repository is for

This repository is the ECO-SYS starting point for **Secure Configuration Baseline**. Its focus is checking the minimum contract fields needed to connect an ECO-SYS component. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The demo validates local service records for an id, version, and health path. It does not contact or deploy services.

## What you will find

- `src/core.js` — tested domain helpers for the ecosystem integration demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A lightweight contract check that gives future integrations a consistent starting point.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Version the contract, add compatibility tests, and connect only explicitly configured service endpoints.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
