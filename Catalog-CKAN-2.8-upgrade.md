This page describes our ongoing notes and planning around upgrading Catalog to CKAN 2.8.


## Background

## Goals

## Assumptions

- Start from a fresh database state (PostgreSQL, Solr, etc.)
- Populate datasets by first importing existing harvest sources and then running the harvesters
- Local testing and development will be done in catalog-app
- Configuration will have to move to catalog-app for proper version control
- datagov-deploy master will still be used for deploying to production

## CKAN Extensions

Status | Name | CKAN Compatibility | Upstream | Notes
-------- | ---- | ------------------ | -------- | -----
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-archiver | 2.1+ | https://github.com/ckan/ckanext-archiver |
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-datagovtheme | any | N/A |
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-datajson ||https://github.com/okfn/ckanext-datajson, or https://github.com/ViderumGlobal/ckanext-datajson|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-extlink ||N/A|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-geodatagov ||N/A|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-googleanalyticsbasic ||N/A|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-harvest | 2.x | https://github.com/ckan/ckanext-harvest | Has some branches which may contain fixes.
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-saml2 ||https://github.com/okfn/ckanext-saml2| The fork (maybe upstream) has a dependency on repoze.who==1.0.18 which conflicts with ckan (repoze.who==2.0)
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-qa ||https://github.com/ckan/ckanext-qa|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-report ||https://github.com/datagovuk/ckanext-report|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-spatial ||https://github.com/ckan/ckanext-spatial|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | ckanext-ga-report ||https://github.com/datagovuk/ckanext-ga-report|
<img src="https://img.shields.io/badge/status-unknown-lightgrey.svg" /> | PyZ3950 ||N/A|


## Rollout plan (rough outline)

1. Create new instances of RDS and Solr hosts
2. Create new instances of web and harvester that can be used to populate and view the CKAN 2.8 application.
3. Populate the CKAN 2.8 instance with existing harvest sources
4. Run the harvesters to populate the instance
5. Verify the CKAN 2.8 instance is working correctly
6. Scale out CKAN 2.8 instance for production scale
7. Cut over the ELB/NetScaler apps to point to CKAN 2.8
8. Remove old CKAN instances (web, harvesters, solr, RDS)