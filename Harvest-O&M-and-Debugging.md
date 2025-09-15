# Harvest O&M
In order to properly manage data.gov's harvest system, we have the following procedures, tools, guidelines, and cadences to make sure things are working properly.
This is meant to be a "living" document, with edits as new discoveries and/or updates are made.

## Error Handling
Most reported errors (validation, transformation, source/job errors, etc) are "expected" errors. If there are recurring issues getting data from a source, or most of a source being invalid, this should be raised to the data provider via team lead.

However, there are jobs that fail due to long-running infrastructure reasons. These are highlighted on the metrics page (prod link to be created) at the bottom, see here.
<img width="1151" height="302" alt="image" src="https://github.com/user-attachments/assets/5d255e8b-c89e-42f3-b5e4-f060c4f35d18" />

These jobs should be examined more carefully. It is possible (actually fairly likely) that the process was killed while waiting for a response from CKAN. We don't know if that load was successful or not. In order to verify:

- Go to the cloud.gov log dashboard like [this](https://logs.fr.cloud.gov/app/dashboards#/view/App-Overview?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:'2025-07-17T20:39:00.000Z',to:'2025-07-17T20:45:00.000Z'))&_a=(description:'',filters:!(),fullScreenMode:!f,options:(darkTheme:!f),query:(language:lucene,query:%2256277bea-68d9-42d0-86c6-2751c8e55b7d%22),timeRestore:!f,title:'App%20-%20Overview',viewMode:view)). Zoom into the right day, and make sure to update the query for the job ID. This will give you a time frame of when the job was running. You can try to utilize the start and end times reported on the job, but the end time might be later (in some cases much later) than the task was actually doing work.
- Use [this CKAN API call](https://catalog-next-dev-datagov.app.cloud.gov/api/action/package_search?q=harvest_source_title:healthdata-gov&fq=metadata_created:%5B2025-07-23T17:00:00Z%20TO%202025-07-23T22:13:00Z%7D&sort=metadata_modified%20DESC), updating the harvest_source_title and the metadata created and modified dates for the job you are looking for. Unfortunately we don't keep track of the job ID, so we have to match on harvest source and timing.
If there are discrepancies in the job counts (either more or less on CKAN than in the harvester), the sync job should be run immediately (details TBD). Likely there are things that need to be updated.

After any sync up process is complete, an evaluation should be done to decide if there is a need to kick off a re-harvest (is the next scheduled harvest far out/nonexistent? How many changes are there normally?).

## Harvest API

The Harvest API gives us a lot of power to be able to find, classify, and debug various issues.
The routes are created [here](https://github.com/GSA/datagov-harvester/blob/main/app/routes.py#L1347-L1390), but can be a bit confusing to parse.
Each of our 6 object types (organizations, harvest_sources, harvest_jobs, harvest_records, harvest_job_errors, and harvest_record_errors) is queryable.
The following simple options are available:

- `page`: the page number you want to extract
- `per_page`: the number of records per page you want to pull
- `paginate`: if you want to utilize pagination or not, defaults to true
- `count`: if you want to get just the count of results, and not the results themselves

The next are more complicated ways to filter or order the data:

- `order_by`: the field(s) you want to be ordered by
- `facets`: a custom "where" type filtering that is safe from SQL injection but allows various comparison.

The `facets` filter can include multiple evaluations, such as finding error records that were created between a start and end time:
https://harvest.data.gov/harvest_record_errors/?facets=date_created%20gt%202025-08-21T22:00:00,%20date_created%20lt%202025-08-21T23:59:59

You can also use ilike_op to search for certain strings: https://harvest.data.gov/harvest_record_errors/?facets=message%20ilike_op%20failed%25

You shouldn't need to quote anything in the facets field. The full list of operators can be seen [here](https://github.com/sqlalchemy/sqlalchemy/blob/main/lib/sqlalchemy/sql/operators.py#L2028).

Please add more useful examples of queries of the H2.0 system here as they are discovered and/or used!

- [Harvest jobs with more than 10 errors](https://harvest.data.gov/harvest_jobs/?facets=records_errored%20gt%2010)
- [Harvest sources with a URL that contain www2](https://harvest.data.gov/harvest_sources/?facets=url%20contains_op%20www2&paginate=false)