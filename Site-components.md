This is a description of all the components make up data.gov.


## [[www.data.gov]]

WordPress site, fondly known as "www". This is the front page of Data.gov and contains resources for the public and agencies about open data.

Instance | Url
-------- | ---
Production | [www.data.gov](https://www.data.gov/)
Staging  | [wordpress-datagov.dev-ocsit.bsp.gsa.gov](https://wordpress-datagov.dev-ocsit.bsp.gsa.gov/)
Sandbox | [wordpress.sandbox.datagov.us](http://wordpress.sandbox.datagov.us/)

## [[catalog.data.gov]]

CKAN app containing an index (or catalog) for many Federal, State, and Municipal datasets.

Environment | Type | Url
-------- | --- | ---
Production | Classic | [catalog.data.gov](https://catalog.data.gov/dataset)
Production | Next | [catalog-next.data.gov](https://catalog-next.data.gov/dataset)
Staging  | Classic | [catalog-datagov.dev-ocsit.bsp.gsa.gov](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/dataset)
Staging  | Next | [catalog-next-datagov.dev-ocsit.bsp.gsa.gov](https://catalog-next-datagov.dev-ocsit.bsp.gsa.gov/dataset)
Sandbox | Classic | [catalog.sandbox.datagov.us](https://catalog.sandbox.datagov.us)
Sandbox | Next | [catalog-next.sandbox.datagov.us](https://catalog-next.sandbox.datagov.us)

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

Environment | Type | Url
-------- | --- | ---
Production | Classic | [catalog.data.gov/csw](https://catalog.data.gov/csw)
Production | Next | [catalog-next.data.gov/csw](https://catalog-next.data.gov/csw)
Staging  | Classic | [catalog-datagov.dev-ocsit.bsp.gsa.gov/csw](https://catalog-datagov.dev-ocsit.bsp.gsa.gov/csw)
Staging  | Next | [catalog-next-datagov.dev-ocsit.bsp.gsa.gov/csw](https://catalog-next-datagov.dev-ocsit.bsp.gsa.gov/csw)
Sandbox | Classic | [catalog.sandbox.datagov.us/csw](https://catalog.sandbox.datagov.us/csw)
Sandbox | Next | [catalog-next.sandbox.datagov.us/csw](https://catalog-next.sandbox.datagov.us/csw)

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

Environment | Type | Url
-------- | --- | ---
Production | Classic | [inventory.data.gov](https://inventory.data.gov)
Production | Next | [inventory-next.data.gov](https://inventory-next.data.gov)
Staging  | Classic |[inventory-datagov.dev-ocsit.bsp.gsa.gov](https://inventory-datagov.dev-ocsit.bsp.gsa.gov)
Staging  | Next |[inventory-next-datagov.dev-ocsit.bsp.gsa.gov](https://inventory-next-datagov.dev-ocsit.bsp.gsa.gov)
Sandbox | Classic |[inventory.sandbox.datagov.us](https://inventory.sandbox.datagov.us)
Sandbox | Next |[inventory-next.sandbox.datagov.us](https://inventory-next.sandbox.datagov.us)


## [[Dashboard]]

Dashboard from Project Open Data scans the 24 CFO act agency for compliance with M-13-13. This system needs work to meet the Open Government Data Act.

Instance | Url
-------- | ---
Production | [labs.data.gov/dashboard](https://labs.data.gov/dashboard)
Staging  | [dashboard-datagov.dev-ocsit.bsp.gsa.gov](https://dashboard-datagov.dev-ocsit.bsp.gsa.gov)
Sandbox | [dashboard.sandbox.datagov.us](https://dashboard.sandbox.datagov.us)

## [[Static sites]]

These static sites are hosted on [Federalist](https://federalist.18f.gov).

