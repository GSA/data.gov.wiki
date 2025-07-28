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
