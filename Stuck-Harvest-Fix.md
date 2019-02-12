The goal is to automate this process so that the system will automatically fix a stuck harvest source after 12 hours (or some amount of fixed time).  This was originally done in the [geodatagov extension](https://github.com/GSA/ckanext-geodatagov/blob/master/ckanext/geodatagov/commands.py#L642), though the process is outdated and needs to be revamped.

To manually force a completion of a harvest job, the harvest object records in the DB that are not processed (marked as complete or error) will need to be marked as an error, and to save that error.

The SQL for saving the unprocessed records is below (replace job_id text with the job that needs to be released):
```
INSERT INTO harvest_object_error ("harvest_object_id", "line", "message", "stage")
SELECT id, 'unknown', 'Unknown error occurred, object did not harvest',  'unknown'
WHERE state <> 'COMPLETE'
AND state <> 'ERROR'
AND harvest_job_id = '';
```

_Note that the above query could be improved by extracting the stage of failure by evaluating which timestamp is null: gathered, fetch_started, fetch_finished, import_started, import_finished, and giving one of these 3 values: Import, Fetch, and Validation._

The SQL for forcing the complete is below (replace job_id text with the job that needs to be released):
```
UPDATE harvest_object
SET state = 'ERROR'
WHERE state <> 'COMPLETE'
AND harvest_job_id = '';
```

Eventually these queries could be run on any jobs that have not had any activity in 12 or more hours. This would look something like:

```
UPDATE harvest_object 
SET state='ERROR' 
WHERE 
state <> 'COMPLETE' AND state <> 'ERROR' 
AND import_finished IS NULL 
AND import_started < now() - '12 hours'::interval;
```