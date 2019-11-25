a.k.a Catalog is a [CKAN](https://ckan.org/) app containing an index (or catalog) for many federal, state, and municipal datasets. This is the main app of Data.gov and is generally what folks are thinking about when they refer to Data.gov.


## Environments

Instance | Url
-------- | ---
Production | [catalog.data.gov](https://catalog.data.gov/dataset)
Staging  | [catalog-datagov.dev-ocsit.bsp.gsa.gov](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/dataset)
ci | [catalog.ci.datagov.us](https://catalog.ci.datagov.us)


## Dependencies

Sub-components:
- ckan

Services:
- apache2
- rds
- redis
- solr