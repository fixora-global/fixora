# FIXORA

**Your Home. Fixed Right.**  
A home-services marketplace prototype connecting customers with service professionals.

## Live preview

- Customer app: https://fixora-global.github.io/fixora/
- Admin panel: https://fixora-global.github.io/fixora/admin.html

## Current project status

FIXORA is an early web-app/PWA prototype. Customer, Professional and Admin interfaces are present, with Supabase authentication and booking-management code. It is **not yet a production-ready or revenue-enabled platform**.

See [PROJECT_AUDIT.md](./PROJECT_AUDIT.md) for the current technical audit, confirmed functionality, known gaps and release checklist.

## Technology

- HTML, CSS and JavaScript
- Supabase Auth and database client
- Web App Manifest and Service Worker
- GitHub Pages hosting

## Important

The repository does not currently include the Supabase database schema/RLS policies, automated tests, payment gateway, commission ledger, native Android build or Play Store package. Database security and complete live booking flows must be verified before public production use.

Never place a Supabase service-role key, passwords or private tokens in frontend code.
