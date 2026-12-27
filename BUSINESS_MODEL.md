# Business & Sustainability Model: `futminna-campus-transit-oss`

## Executive Summary
Deploying a campus shuttle tracking API and mobile client across Nigerian universities requires balancing **zero-cost student/research adoption** with **sustainable infrastructure and maintenance funding**. University IT budgets in Nigeria are often constrained, foreign-currency cloud billing creates FX exposure, and student developers drive rapid localization—making open-source governance essential.

## Monetization Strategy Comparison

| Dimension | Open-Core Model | Managed SaaS (Hosted + Support) |
| :--- | :--- | :--- |
| **Core Offering** | Free OSS tracking API, map client, basic GTFS/route feeds | Hosted multi-tenant cloud, SLA uptime, SMS/USSD fallback, analytics |
| **Paid Tier / Add-ons** | Commercial SSO (LDAP/SAML), audit logs, fleet ERP connectors, white-label apps | Dedicated/regional hosting, onboarding, staff training, custom integrations |
| **Primary Buyers** | Tech-capable university ICT units, system integrators, transport contractors | Vice-Chancellors/Student Affairs offices, private universities, PPP shuttle operators |
| **FX & Infra Risk** | Lower vendor lock-in; schools pay their own hosting | Higher exposure to USD cloud costs unless priced in NGN with local/hybrid hosting |
| **Community Appeal** | Strong for student contributors; risk of perceived "feature gating" | Strong if core self-hosting remains free and transparent |

### Recommended Hybrid Path for Nigeria
Start with **Managed SaaS + Paid Implementation/Support** as the primary revenue engine (annual institutional contracts or per-shuttle PPP fees), while keeping the **Open-Core boundary narrow** (strictly enterprise compliance/ERP connectors rather than basic live tracking). This avoids alienating student contributors while giving universities predictable procurement items.

## IP Protection & Community Trust
- **License Clarity:** Publish the core repository under a clear OSI-approved license (e.g., Apache-2.0 or MIT for maximum institutional adoption, or AGPLv3 if pursuing dual licensing).
- **Trademark & Naming Policy:** Reserve the `FUTMINNA` name/marks for institutional authorization; separate project branding so forks can serve other universities without confusion.
- **Contributor Rights:** Document copyright/DCO expectations in `CONTRIBUTING.md` so contributions have a clean provenance chain for enterprise audits.
- **Trust Safeguards:** Never paywall safety-critical features (SOS alerts, accessibility, offline caching) and publish a clear roadmap distinguishing community PRs from paid custom work.

## Rollout Roadmap (Nigerian Universities)
1. **Phase 1 (Pilot):** Self-hosted pilot at FUTMinna with student maintainers and telemetry tuning for low-bandwidth networks.
2. **Phase 2 (Replication):** Packaging Docker/compose templates for neighboring federal/state universities.
3. **Phase 3 (Commercial Contracts):** Annual support SLAs, transport union dashboards, and optional managed hosting.
