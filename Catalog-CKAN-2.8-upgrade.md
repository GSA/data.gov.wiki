This page describes our ongoing notes and planning around upgrading Catalog to CKAN 2.8.


## Background

## Goals

## Assumptions

- Start from a fresh database state (PostgreSQL, Solr, etc.)
- Populate datasets by first importing existing harvest sources and then running the harvesters
- Local testing and development will be done in catalog-app
- Configuration will have to move to catalog-app for proper version control
- datagov-deploy master will still be used for deploying to production


## Rollout plan (rough outline)

1. Create new instances of RDS and Solr hosts
2. Create new instances of web and harvester that can be used to populate and view the CKAN 2.8 application.
3. Populate the CKAN 2.8 instance with existing harvest sources
4. Run the harvesters to populate the instance
5. Verify the CKAN 2.8 instance is working correctly
6. Scale out CKAN 2.8 instance for production scale
7. Cut over the ELB/NetScaler apps to point to CKAN 2.8
8. Remove old CKAN instances (web, harvesters, solr, RDS)