# Harvesting 2.0

Harvesting 2.0 (H2.0) is Data.gov's current harvest pipeline, replacing the legacy CKAN-based harvester. The system is live as of 2025.

## Terminology
- `record`: a metadata file/set that describes a dataset
- `catalog`: a collection of records published together from a department/bureau/agency/program
- `federal catalog`: the Data.gov collection of metadata records across the federal government
- `ETL`: Extract, Transform, Load -- the framework used by the harvester
- `source state`: Data.gov's copy of the harvest source at a point in time (WAF, JSON, etc.)
- `sourceId`: UUID generated on creation of a new harvest source
- `jobId`: UUID generated when a new job is initiated
- `recordId`: UUID generated to track status of a record within the pipeline

## Technologies
- `Postgres` -- object-relational database
- `Redis` -- in-memory keystore

## Resources
- [datagov-harvester](https://github.com/GSA/datagov-harvester) -- source code and README
- See [[Harvest O&M and Debugging]] for operational procedures

> Note: This page was originally a planning document for the H2.0 build. Architecture diagrams and roadmap content have been removed as the implementation diverged from the original plan. Current system documentation lives in the repo README and the O&M wiki page above.