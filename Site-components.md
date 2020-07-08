This is a description of all the components make up data.gov.


## [[www.data.gov]]

Wordpress site. This is the front page of Data.gov and contains resources for the public and agencies about Open Data.

Instance | Url
-------- | ---
Production | [www.data.gov](https://www.data.gov/)
Staging  | [wordpress-datagov.dev-ocsit.bsp.gsa.gov](https://wordpress-datagov.dev-ocsit.bsp.gsa.gov/)
Sandbox | [wordpress.sandbox.datagov.us](http://wordpress.sandbox.datagov.us/)

## [[catalog.data.gov]]

CKAN app containing an index (or catalog) for many Federal, State, and Municipal datasets.

Instance | Url
-------- | ---
Production | [catalog.data.gov](https://catalog.data.gov/dataset)
Staging  | [catalog-datagov.dev-ocsit.bsp.gsa.gov](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/dataset)
Sandbox | [catalog.sandbox.datagov.us](https://catalog.sandbox.datagov.us)

### Subcomponents
- ckan


### Services
Catalog consumes these services:

- apache2
- rds
- redis
- solr


## [[CSW]] (PyCSW)

CSW or [PyCSW](https://github.com/GSA/pycsw) provides the [Catalog Service for Web](https://en.wikipedia.org/wiki/Catalogue_Service_for_the_Web) (CSW) API for accessing geospatial metadata contained in the CKAN Catalog. A nightly job imports all datasets from CKAN. Historically, it has been treated as a component of Catalog, but it should function as its own application with a dependency on Catalog.

CSW comes in two flavors, csw-all (`/csw-all`) and csw-collection (`/csw`). csw-all exposes all 3+ million datasets while csw-collection only exposes the top-level [[Collections]].

Instance | Url
-------- | ---
Production | [catalog.data.gov/csw](https://catalog.data.gov/csw)
Staging  | [catalog-datagov.dev-ocsit.bsp.gsa.gov/csw](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/csw)
Sandbox | [catalog.sandbox.datagov.us/csw](https://catalog.sandbox.datagov.us/csw)

### Subcomponents
- pycsw

### Services
- Catalog
- apache2
- rds


## [[inventory.data.gov]]

Used by federal agencies to manage metadata for their datasets. Inventory is used to generate the agency's data.json.

### Subcomponents
- ckan
- datapusher

### Services
Inventory consumes these services:

- apache2
- rds
- redis
- solr

Instance | Url
-------- | ---
Production | [inventory.data.gov](https://inventory.data.gov)
Staging  | [inventory-datagov.dev-ocsit.bsp.gsa.gov](https://inventory-datagov.dev-ocsit.bsp.gsa.gov)
Sandbox | [inventory.sandbox.datagov.us](https://inventory.sandbox.datagov.us)


## CRM

The public Data.gov Help Desk (customer relationship management) system. Issues with datasets, requests for datasets, and general questions are submitted here. We are in the process of phasing out CRM.

Instance | Url
-------- | ---
Production | [labs.data.gov/crm](https://labs.data.gov/crm)
Staging  | [crm-datagov.dev-ocsit.bsp.gsa.gov](https://crm-datagov.dev-ocsit.bsp.gsa.gov)
Sandbox | [crm.sandbox.datagov.us](https://crm.sandbox.datagov.us)

## [[Dashboard]]

Dashboard from Project Open Data scans the 24 CFO act agency for compliance with M-13-13. This system needs work to meet the Open Government Data Act.

Instance | Url
-------- | ---
Production | [labs.data.gov/dashboard](https://labs.data.gov/dashboard)
Staging  | [dashboard-datagov.dev-ocsit.bsp.gsa.gov](https://dashboard-datagov.dev-ocsit.bsp.gsa.gov)
Sandbox | [dashboard.sandbox.datagov.us](https://dashboard.sandbox.datagov.us)

## [[Static sites]]

These static sites are hosted on [Federalist](https://federalist.18f.gov).

