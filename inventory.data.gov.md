a.k.a Inventory is used by federal agencies to manage metadata for their datasets. Inventory is used to generate the agency's data.json which must be hosted on the agency's website (e.g. agency.gov/data.json). Inventory is a [CKAN](https://ckan.org/) instance and can be used to host datasets in addition to metadata.

## Environments
Instance | Url
-------- | ---
Production | [inventory.data.gov](https://inventory.data.gov)
Staging  | [inventory-datagov.dev-ocsit.bsp.gsa.gov](https://inventory-datagov.dev-ocsit.bsp.gsa.gov)
sandbox | [inventory.sandbox.datagov.us](https://inventory.sandbox.datagov.us)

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

## Logs

- /var/log/inventory/ckan.custom.log
- /var/log/inventory/ckan.error.log
- /var/log/inventory/datapusher.custom.log
- /var/log/inventory/datapusher.error.log


## Common tasks

### Importing from data.json

[ckanpyimport](https://github.com/GSA/ckanpyimport) is used in onboarding new agencies to inventory.data.gov. This tool imports datasets from a data.json file.

The import script will happily [create duplicates](https://github.com/GSA/ckanpyimport/issues/4), so if there are any existing datasets in the organization, you probably should delete them all first.

Run this from the jumpbox using `nohup` or `tmux` so that disconnecting your session does not interrupt the script. The script can take a while depending on how many packages need to be imported (~2 hours for 1000 datasets). You should also test against staging before running against production.


## Alert conditions