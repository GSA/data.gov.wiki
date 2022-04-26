Dashboard from Project Open Data scans the 24 CFO act agency for compliance with M-13-13. This system needs work to meet the Open Government Data Act.


## Environments

Instance | Url
-------- | ---
Production | [dashboard.data.gov](https://dashboard.data.gov/)
Staging  | [dashboard-stage-datagov.app.cloud.gov](https://dashboard-stage-datagov.app.cloud.gov/)
Development | [dashboard-dev-datagov.app.cloud.gov](https://dashboard-dev-datagov.app.cloud.gov/)


## Common tasks

### Database dump
_Old content, need to add functionality to https://github.com/GSA/cf-backup-manager and update_

Occasionally we need data for development. These commands are run from one of the dashboard-web hosts.

First, set the database credentials from the application in your shell.

    $ source /var/www/dashboard/current/.env

Then, create a compressed archive.

    $ mysqldump -h $DB_HOST -u $DB_USER -p $DB_NAME | grep -v 'INSERT INTO \`ci_logs\` VALUES'  | gzip > $(date +%Y-%m-%d)-staging-dashboard.sql.gz

Supply `$DB_PASSWORD` when prompted. You can use `scp` to retrieve the file.

(Note that this command will omit the content of the `ci_logs` table to make the dump smaller. If you need the content of `ci_logs`, omit the `grep` from the pipe.)


## Worker tasks

The Dashboard has two nightly jobs that scan the agency data.json files. Quarterly, the dashboard compiles the results into a milestone. The job does not take the date range as a parameter, so if a job is skipped, that data will never be re-populated (see [#1196](https://github.com/GSA/datagov-deploy/issues/1196)).

- [github action](https://github.com/GSA/project-open-data-dashboard/actions/workflows/crawl.yml), 
[code](https://github.com/GSA/project-open-data-dashboard/blob/main/.github/workflows/crawl.yml)
- [github action](https://github.com/GSA/project-open-data-dashboard/actions/workflows/crawl-long.yml),
[code](https://github.com/GSA/project-open-data-dashboard/blob/main/.github/workflows/crawl-long.yml)


## Alerts

### Cron failures

If the jobs (e.g. dashboard-cfo-act-full-scan) repeatedly fail ([example](https://github.com/GSA/datagov-deploy/issues/1099)), this should be investigated immediately because the dashboard will become more and more out of date.

## Health Checks
The netscaler configuration verifies that sites are working and directs traffic only to working machines. To check that the server is responding appropriately, Netscaler checks with request `HEAD https://{host_name}/dashboard/healthcheck` endpoint, expecting a `200` response code, to verify it is working as expected. [Latest health check configuration](https://docs.google.com/spreadsheets/d/1Qee_TQuLGEASnZ08v1rLBf47kes2KDSoPPTphfXNfc4). 
