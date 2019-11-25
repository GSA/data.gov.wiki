a.k.a Inventory is used by federal agencies to manage metadata for their datasets. Inventory is used to generate the agency's data.json which must be hosted on the agency's website (e.g. agency.gov/data.json). Inventory is a [CKAN](https://ckan.org/) instance and can be used to host datasets in addition to metadata.

## Environments
Instance | Url
-------- | ---
Production | [inventory.data.gov](https://inventory.data.gov)
Staging  | [inventory-datagov.dev-ocsit.bsp.gsa.gov](https://inventory-datagov.dev-ocsit.bsp.gsa.gov)
ci | [inventory.ci.datagov.us](https://inventory.ci.datagov.us)

## Dependencies
Sub-components:
- ckan
- datapusher

Services:
- apache2
- rds
- redis
- s3
- solr