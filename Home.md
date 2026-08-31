Welcome to the Data.gov wiki. Pages are grouped below by topic — see the sidebar for the full alphabetical list.

## System components

The applications and sites that make up Data.gov, plus how to manage them.

- **[[Site components]]** — Map of everything that makes up Data.gov
- **[[www.data.gov]]** — Public homepage (WordPress, cloud.gov Pages)
- **[[catalog.data.gov]]** — Dataset search/discovery app (Python/Flask + OpenSearch)
- **[[harvest.data.gov]]** — Automated metadata ingestion service
- **[[Harvester APIs]]** — The three APIs for accessing harvest data: Harvest API, api.gsa.gov, api.data.gov
- **[[inventory.data.gov]]** — Agency-facing metadata management (CKAN)
- **[[Static sites]]** — resources.data.gov, strategy.data.gov
- **[[Updating organization logos on Catalog]]** — How to add/update an org's logo

## Harvesting

How agency metadata gets pulled in, and how to debug it when it doesn't.

- **[[harvest.data.gov]]** — Current harvest pipeline: architecture, terminology, job types
- **[[Harvest O&M and Debugging]]** — Operational procedures, Harvest API query examples
- **[[Broken Harvest Sources]]** — Diagnosing agency-reported harvest source issues
- **[[Examples of Harvest Job Errors]]** — Catalog of known error types and what they mean

## DCAT-US

The metadata standard Data.gov catalogs to. See also [[Harvester APIs]] for validator support status.

- **[[DCAT-US 3.0]]** -- The incoming metadata standard: what's new, status, known gaps
- **[[DCAT-US 1.1 vs 3.0]]** -- Field-by-field comparison of the two DCAT-US versions
- **[DCAT-US 3 Technical Implementation FAQ](https://github.com/GSA/dcat-us/wiki/DCAT-US-3-Technical-Implementation-FAQ)** -- Agency Q&A, maintained on the dcat-us wiki

## Operations & monitoring

Runbooks, on-call responsibilities, and where to look when something's wrong.

- **[[Operations and Monitoring]]** — Runbook, O&M responsibilities, metrics, New Relic, break-glass deploys

## Infrastructure & security

Platform, networking, auth, and the security processes we follow around them.

- **[[Infrastructure and Security]]** — cloud.gov, DNS, certs, VPN, WAF, Login.gov, dependency scanning

## Team & process

Onboarding, collaboration norms, and day-to-day team conventions.

- **[[Team and Process]]** — Onboarding, PR templates, Slack, Docker conventions, team history

## Legacy CKAN reference (inventory.data.gov only)

catalog.data.gov migrated off CKAN to a custom Python/Flask app in 2025. These pages now apply **only to inventory.data.gov**, which remains CKAN-based, unless noted otherwise.

- **[[Legacy CKAN Reference]]** — CKAN commands/API, Solr, legacy harvest fixes, geospatial metadata

## Deprecated / superseded

Kept for history — not needed day-to-day.

- **[[Alerts Event - Standard Operating Procedure]]** → moved to [[Runbook]]
- **[[Web Application Security Scans]]** → moved to [[Operation and Maintenance Responsibilities]]
- **[[Keypair Rotation]]** — deprecated
- **[[Nessus Agent Upgrade]]** — deprecated
- **[[BSP or FCS requests]]** — being phased out
