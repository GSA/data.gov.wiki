This is a description of all the components make up data.gov.


## Datagov

Wordpress site.

Instance | Url
-------- | ---
Production | [www.data.gov](https://www.data.gov/)
Staging  | [wordpress-datagov.dev-ocsit.bsp.gsa.gov](https://wordpress-datagov.dev-ocsit.bsp.gsa.gov/)


## Catalog

CKAN app containing an index (or catalog) for many Federal, State, and Municipal datasets.

Instance | Url
-------- | ---
Production | [catalog.data.gov](https://catalog.data.gov/dataset)
Staging  | [catalog-datagov.dev-ocsit.bsp.gsa.gov](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/dataset)


### Subcomponents
- ckan
- pycsw

[PyCSW](https://github.com/GSA/pycsw) provides the [Catalog Service for Web](https://en.wikipedia.org/wiki/Catalogue_Service_for_the_Web) (CSW) API for accessing geospatial metadata contained in the CKAN Catalog. A nightly job imports all datasets from CKAN.


### Services
Catalog consumes these services:

- apache2
- rds
- redis
- solr


## Inventory

### Subcomponents
- ckan
- datapusher

### Services
Inventory consumes these services:

- apache2
- rds
- redis
- solr


## CRM

## Dashboard

Instance | Url
-------- | ---
Production | [labs.data.gov/dashboard](https://labs.data.gov/dashboard)
Staging  | [dashboard-datagov.dev-ocsit.bsp.gsa.gov](https://dashboard-datagov.dev-ocsit.bsp.gsa.gov)


## Static sites (Jekyll)
