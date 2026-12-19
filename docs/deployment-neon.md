# Render Free + Neon Free — December 18, 2026

The existing [CareConnect URL](https://careconnect-demo-rc0t.onrender.com) now uses a new Neon PostgreSQL 18 database. The owner approved rebuilding the original synthetic demonstration instead of recovering later edits from the expired Render database. This is a rebuild, not an export of the expired database. No code, test definitions, historical test outcomes or screenshot evidence was removed. The old database was not deleted or upgraded; Render may still remove it under its expiry policy.

Render hosts the compiled React frontend and Django backend. Neon stores accounts, sessions, synthetic records and audit events. The existing application uses CC_DB_NAME, CC_DB_USER, CC_DB_PASSWORD, CC_DB_HOST and CC_DB_PORT. PGSSLMODE=require enables TLS. Secret values are stored only in the service environment.

## Reproduce a new deployment

Create a free Neon project in the same region as the Render application. Use the direct connection details because startup runs migrations. Deploy the Docker web service on Render Free using render-neon.yaml and provide the five database fields. The original render.yaml is historical trial configuration and provisions an expiring Render database; do not apply it for this architecture. Do not sync a new Blueprint against existing resources without reviewing its plan.

Startup runs migrations and initialize_public_demo, which preserves an already-initialized database. Keep CC_PRODUCTION=1 and CC_PUBLIC_DEMO=1. Never enable real patient data or paid AI services on this demonstration.

## Verified after rebuilding

- Render deployment reported live.
- /api/healthcheck/ returned HTTP 200.
- Neon contained 21 recorded migrations and 8 original demonstration accounts.
- Browser sign-in as patient succeeded, showing appointments, results, messages and medications; the session survived a page reload.
- The observatory retains the independent 660-test MyChart suite and its original evidence.

The new Blueprint was validated against Render's published JSON Schema; the Render CLI was not installed. It was not applied to the existing service, which was updated directly. Free services can sleep, and both providers have usage limits. No paid resource was selected.
