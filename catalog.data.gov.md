**[Application Repo](https://github.com/GSA/datagov-catalog)**

a.k.a Catalog is the public-facing dataset discovery and search application for Data.gov. It serves 515,000+ datasets from 120+ federal, state, municipal, university, and tribal publishing organizations. This is the main app of Data.gov and is generally what folks are thinking about when they refer to Data.gov.

This is a custom Python/Flask application that replaced the legacy CKAN-based catalog in 2025. It reads from the shared harvest database managed by [datagov-harvester](https://github.com/GSA/datagov-harvester) (it does not write to it -- all dataset metadata is written by the harvester) and uses OpenSearch for full-text search.

## Environments

Instance | Url
-------- | ---
Production | [catalog.data.gov](https://catalog.data.gov)
Staging | [catalog-stage.data.gov](https://catalog-stage.data.gov)
Development | [catalog-dev.data.gov](https://catalog-dev.data.gov)
Legacy catalog (CKAN-based, running through fall 2026) | [catalog-old.data.gov](https://catalog-old.data.gov)

All environments run on cloud.gov, cf space names `prod`, `staging`, and `development`.

## Dependencies

- **Web app**: Python/Flask, served via NGINX proxy on cloud.gov
- **Database**: Shared Postgres instance managed by datagov-harvester (`datagov-harvest-db` service) -- read-only
- **Search**: OpenSearch (`((app_name))-opensearch` cloud.gov service)
- **Storage**: S3 for sitemaps and static assets
- **Monitoring**: New Relic
- **Logging**: Logstack (cloud.gov log drain)

The SQLAlchemy models are duplicated locally in `app/models.py` for isolation; the app interacts with the shared DB through `CatalogDBInterface` (`app/database/interface.py`).

## Logs

See New Relic and/or the [cloud.gov wiki page](https://github.com/GSA/data.gov/wiki/cloud.gov) for how to review logs.

## Search indexing

Opensearch is kept in sync with Postgres via a daily batch job. The `flask search sync` command clears the OpenSearch index and re-indexes every dataset from Postgres. See [docs/opensearch.md](https://github.com/GSA/datagov-catalog/blob/main/docs/opensearch.md) in the repo for details on pagination and query handling.

## Duplicate datasets

The old CKAN-based system could harvest the same dataset twice under different identifiers, requiring manual cleanup via SQL queries and a standalone `datagov-dedupe` tool. That failure mode no longer exists in the current pipeline: `datagov-harvester`'s `HarvestSource.filter_duplicate_identifiers()` (in [harvester/harvest.py](https://github.com/GSA/datagov-harvester/blob/main/harvester/harvest.py)) checks every incoming record's identifier against the others in the same job *before* processing. Duplicates are recorded as a `harvest_record_error` (rather than becoming a dataset) and dropped from the job.

If you're debugging why a dataset didn't show up after a harvest, check for duplicate-identifier errors on the job via the Harvest API rather than looking for duplicate rows in `dataset` -- see [Harvest O&M and Debugging](https://github.com/GSA/data.gov/wiki/Harvest-O%26M-and-Debugging) for query examples.

## Deployment

Deployments run automatically via GitHub Actions ([deploy.yml](https://github.com/GSA/datagov-catalog/blob/main/.github/workflows/deploy.yml)) on push to `main`:

1. **Lint** -- ruff
2. **Deploy to staging** -- deploys to the `staging` cloud.gov space, runs a smoke test
3. **Deploy to prod** -- deploys to the `prod` cloud.gov space after staging succeeds, runs a smoke test
4. **Lighthouse CI audit** -- runs against prod after deploy

For emergency deployments outside of the normal CI/CD pipeline, see [Break Glass deployment](https://github.com/GSA/data.gov/wiki/Break-Glass-deployment).

## Related resources

- [datagov-catalog README](https://github.com/GSA/datagov-catalog#readme) -- local dev setup, environment variables, architecture
- [harvest.data.gov](https://harvest.data.gov) -- harvest pipeline UI
- [datagov-harvester](https://github.com/GSA/datagov-harvester) -- harvester source code and shared DB owner
- [[Updating organization logos on Catalog]]

---
_This page previously described the legacy CKAN-based catalog (SOLR, ckan-php-manager, apache2/Ansible ops). That system is now `catalog-old.data.gov`; this page covers the current Flask/OpenSearch app. Updated 2026-07-23._
