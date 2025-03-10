# Operation and Maintenance Responsibilities

As part of day-to-day operation of Data.gov, there are many Operation and Maintenance (O&M) responsibilities. This page documents the cadence of these tasks, as well as how to perform them. Where possible, we should make these tasks _notification driven_, meaning that the system generates a notification when an action is necessary, and instructs the operator on how to perform the action.

This role is about **triage** and not about resolving everything that comes up. By dedicating one team member to O&M, the rest of the team can focus on the Sprint Backlog without fear of something slipping through the cracks.

# Compliance responsibilities

As part of Data.gov's Authority to Operate (ATO), there are a number of additional responsibilities that we include in Operation & Maintenance. Not only is it useful to have a single place where our compliance processes are documented, but it also helps us document and provide evidence for self-assessments and audits.

Compliance responsibilities should mark the control that is being addressed and include any information on how to provide evidence that the control is being met e.g. how to generate a screenshots or a link to evidence we've used in the past.

# O&M Triage rotation

Instead of having the entire team watching notifications and risking some notifications slipping through the cracks, we have created an O&M Triage role. One person on the team is assigned the Triage role which rotates each week.

The Triage person is responsible for watching notifications and triaging any required actions based on severity. If the issue is resolved quickly (under 2 hours), the Triage person may do the work immediately. Otherwise, the Triage person should record a GitHub issue in [GSA/data.gov](https://github.com/GSA/data.gov/issues). If the issue is urgent, the Triage person should ask for help in Slack and get the issue assigned immediately. Otherwise, the issue will be scheduled into a sprint just like any other work.

The Triage role is not about _doing_ the work of O&M but making sure the work is _tracked_ and scheduled appropriately.

The Triage person is expected to be dedicated, full-time, to the Triage role over the course of the sprint. Majority of the work involves watching notification channels (email and slack). If there are no notifications to respond to, the Triage person should look at tech debt stories that make it easier for themselves and others to perform the triage role. The Triage person may also pick up feature work as long as they have bandwidth to do so.

# Ad-hoc/daily

## Responding to technical support issues (ad-hoc email)

Inbound requests from the public are sent to datagov@. The customer support folks manage and respond to these requests. When a technical fix or response is needed it is escalated to datagovhelp@ where the Operations and Maintenance (O&M) point of contact should triage the request.

- [ ] If urgent, raise the issue in [#datagov-devsecops].
- [ ] Create a [GH issue](https://github.com/GSA/data.gov/issues/new/choose) for any support issue requiring more than 30 minutes of work.

Not unusual to not receive many emails.

## Automated dependency updates (ad-hoc GitHub PRs)

GitHub offers a service ([dependabot](https://dependabot.com/)) that will scan the dependencies of our GitHub repos and publish [Pull Requests](https://github.com/GSA/inventory-app/pull/16) to update dependencies. In some cases, these address security vulnerabilities and should be reviewed and merged as soon as possible.

[Snyk](https://snyk.io/) also publishes PRs for dependency updates for security vulnerabilities. Follow [[this guide for triaging snyk alerts|Dependency scanning]].

To be able to track these PRs, it's best practice to watch the repos which will notify on any updates to those repos, like:
- [catalog.data.gov](https://github.com/GSA/catalog.data.gov/pulls)
- [inventory-app](https://github.com/GSA/inventory-app/pulls)
- [resources.data.gov](https://github.com/GSA/resources.data.gov/pulls)

There are weekly emails that are sent out, but the primary management is via GitHub PRs. The synk console can always be checked: https://app.snyk.io/org/data.gov.

## Harvest job report (daily email report)

Everyday you should get these emails:

- **Catalog - Harvesting Job Successful - Summary Notification**
	- The harvest job needs to be completed in <24hrs (this is due to harvest jobs that get cancelled at 24hrs do not get counted as errors)
- **Catalog - Harvesting Job - Error Notification**
	- Note that a lot of errors are expected; for example uploading a large GIS dataset.
        - Validation errors can be safely ignored.

Please see [Examples of Harvest Job Errors](https://github.com/GSA/data.gov/wiki/Examples-of-Harvest-Job-Errors).

Also see a [list of known broken harvest sources](https://github.com/GSA/data.gov/wiki/Broken-Harvest-Sources).

These should be scanned for large numbers of errors or anything that jumps out as a systemic problem. For example, you may get harvest reports with no changes from many/multiple harvest jobs. This probably means that the harvest job has stalled out and that the job has run for 24hrs without doing any harvesting. See [this  issue](https://github.com/GSA/data.gov/issues/796) for details.

You may create issue tickets for errors or reach out to data providers about their errors as you have time.


## Update notifications (slack [#datagov-notifications](https://gsa-tts.slack.com/archives/CLDSWEML1))

In order to keep up-to-date with third-party open source libraries, we subscribe to updates. GitHub [dependabot](https://dependabot.com/) handles some of these, but not all. The goal is not to be on the bleeding edge of these technologies. The goal is to not lag so far behind that when we _must_ update, the work is not insurmountable.

- [ ] Assess if the library/dependency/role should be updated. Emoji :heavy_check_mark: the notification so we know it's been triaged.
- [ ] Create a GH issue if the work involved is non-trivial.

## Triaging system alerts (slack [#datagov-alerts](https://gsa-tts.slack.com/archives/C4RGAM1Q8))

Every notification on this channel should be acknowledged and investigated.

Tools include:

* New Relic to check performance
* Basic user testing: checking if site is down
* Requesting help from the team

If a notification is firing too frequently, consider changing alert notification settings or thresholds. You are encouraged to create tickets for issues or pain points, you don't need to do them all yourself.

### Automated Issue Creation

Issues are automatically created in the following cases and need to be triaged:
- [Catalog Issues](https://github.com/GSA/catalog.data.gov/issues)
- [Inventory Issues](https://github.com/GSA/inventory-app/issues)
- [ ] Deployment Failures for catalog and inventory
    - [Catalog Action](https://github.com/GSA/catalog.data.gov/actions/workflows/publish.yml)
    - [Inventory Action](https://github.com/GSA/inventory-app/actions/workflows/deploy.yml)
- [ ] Restart Failures for catalog and inventory
    - [Catalog Action](https://github.com/GSA/catalog.data.gov/actions/workflows/restart.yml)
    - [Inventory Action](https://github.com/GSA/inventory-app/actions/workflows/restart.yml)
- [ ] Automated CKAN Task Failures for catalog

Pull Requests are automatically created for Snyk Scans for Catalog and Inventory.

## Complete O&M Event Reports as Necessary

Our O&M rotation takes notes in those weekly issues about what they have dealt with. Sometimes events occur that are more than just routine. To help with learning how to efficiently respond to future events, we take notes in the [O&M Events Reports Page](https://github.com/GSA/data.gov/wiki/Operation-and-Maintenance-Event-Notes).

# Weekly

## Duplicate Check
Check for duplicates on the catalog.data.gov site. The following URL's should be 0 or extremely close to 0:
- [Catalog DCAT-US API dupe check](https://catalog.data.gov/api/action/package_search?facet.field=[%22identifier%22]&facet.limit=-1&facet.mincount=2&rows=0). Check `result.facets.identifier` list, ignore `identifier`s that are likely to be common (like low `int`s, etc) as they are likely different orgs, investigate things that look like they should be globally unique (`guid`s, URLS, etc) either via the Catalog UI or API
    * Via the API: call `https://catalog.data.gov/api/action/package_search?q=identifier:%22{ID}%22&facet.field=[%22organization%22]`, replacing `{ID}` with above
    * Via the UI: Search with `identifier:{ID}` like so:
 
        ![image](https://user-images.githubusercontent.com/91547795/221980504-28ad2aad-e3de-480f-a9e1-999bc6ad399d.png)

- [Catalog Geospatial API duplicate check](https://catalog.data.gov/api/action/package_search?facet.field=[%22guid%22]&facet.limit=-1&facet.mincount=2&rows=0). Check `result.facets.guid` list, ignore `guid`s that are likely to be common (like low `int`s, etc) as they are likely different orgs, investigate things that look like they should be globally unique (`guid`s, URLS, etc) either via the Catalog UI or API
    * Via the API: call `https://catalog.data.gov/api/action/package_search?q=guid:%22{ID}%22&facet.field=[%22organization%22], replacing `{ID}` with above
    * Via the UI: Search with `guid:{ID}` like so:

        ![image](https://user-images.githubusercontent.com/91547795/221980792-f708f63f-b500-4833-a88b-b52d496b1385.png)

### What to do if you find a large (>40) number of duplicates?

There is a problem, create a bug ticket to investigate further. If desired, you can use [this bash script](https://gist.github.com/FuhuXia/7fa1efbcbbe3e859aef2014ea8ad55a5) to programmatically filter out items that exist in multiple organizations (as allowed by the metadata specs and harvester, although we should push those that use "simple" identifiers to use more unique/complex ones).

### What types of duplicates are not concerning?

- Dupes that have different harvest sources (field: `harvest_source_title`)
- Maybe that is the only case that is ok?

### What types of duplicates are concerning?

- Dupes that have the same harvest source (field: `harvest_source_title`)
- Dupe that does not have a harvest source (`harvest_source_title`) at all
- Probably more to be added later

If a more detailed analysis is need, try running the [de-dupe organization overview job](https://github.com/GSA/datagov-dedupe/actions/workflows/check_org_duplicates.yml) for details per organization.

## AU-3 and AU-6 Log auditing

TODO - design process around new relic

  - what is mvp?
  - what is long term automated solution?
  - may require capturing login/logout events (eg run query to check all logins this week)

[New Relic](https://one.newrelic.com/logger)

Utilize [New Relic log review notes](https://github.com/GSA/data.gov/wiki/Log-Review) for current process...


## Solr
- Verify each Solr Leader/Followers are functional

Use this command to find Solr URLs and credentials in the `prod` space.

```bash
cf t -s prod && cf env catalog-web | grep solr -C 2 | grep "uri\|solr_follower_individual_urls\|password\|username"
```

- Verify their Start time is in sync with Solr Memory Alert history at path `/solr/#/`
- Verify each follower stays with Solr leader at path `/solr/#/ckan/core-overview`
- Verify each Solr is responsive by running a few queries at `/solr/#/ckan/query`
- Inspect each Solr's logging for abnormal errors at `/solr/#/~logging`

- Examine the Solr Memory Utilization Graph to catch any abnormal incidences.

- Log in to `tts-jump` AWS account* and switch role to `SSBDev`, go to custom [SolrAlarm dashboard](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#dashboards:name=CatalogProdSolr;start=PT72H) to see the graph for the past 72 hours. There should not be any Solr instance that has MemoryUtilization go above 90% threshold without getting restarted. Each Solr should not restart too often (more than a few times a week)

* for help logging into AWS, see troubleshooting below

# Monthly

## System inventory check (report from ISSO)

TODO - is this still needed? if so, what is still needed?

The monthly inventory report contains a spreadsheet of all of our hosts, their IP addresses, what OS version they are running, and what URL they are serving. We maintain our [System Inventory](https://docs.google.com/spreadsheets/d/1ZYahWuDasufr8VXCHJSlrXHB6-UYk7g2agU87MMKnCk/edit) as a living document.

[Proposed change]
The monthly inventory report contains a spreadsheet of all of our external URLs for our apps hosted on cloud.gov. 
We maintain our [System Inventory](https://docs.google.com/spreadsheets/d/1xnAF0RQgMSdJeU_BpUOELsxsVD63P_AwDL7d2XdiseU) as a living document.

- [ ] Check that the report matches the changes in our [living document](https://docs.google.com/spreadsheets/d/1ZYahWuDasufr8VXCHJSlrXHB6-UYk7g2agU87MMKnCk/edit).

## NetSparker compliance scan (report from ISSO)

When this report is received, upload the PDF reports to the [Data.gov Drive](https://drive.google.com/drive/folders/1hIhACD62lOJpjEgQdTsPNnp7rrYDUkzH) and create an [assessment document](https://drive.google.com/drive/folders/1cIeRyvUnvyX4r-BGOhJVlUDd7zExEBoO). For any Medium, High, or Critical issues, create GitHub issues in [GSA/data.gov] and link to relevant bookmark within the assessment document. This allows us to keep private details secure but still track the issue on our public Kanban board.

- [ ] Identify if there are any Medium, High, or Critical severity issues.
- [ ] Upload reports to the [Data.gov Drive](https://drive.google.com/drive/folders/1hIhACD62lOJpjEgQdTsPNnp7rrYDUkzH).
- [ ] Create an [assessment document](https://drive.google.com/drive/folders/1cIeRyvUnvyX4r-BGOhJVlUDd7zExEBoO) for summary and discussion of issues.
- [ ] Create GitHub issues for each item in order to track progress. Keep any sensitive details in the assessment document.
- [ ] Assign each issue to a [compliance milestone](https://github.com/GSA/data.gov/milestones)
- [ ] Create a TODO ??

### Background

[Netsparker](https://www.netsparker.com/) scans come in two flavors, authenticated and unauthenticated. Authenticated scans are done with credentials, as a logged in user, while unauthenticated scans involve no credentials, just as the public internet sees the site. GSA policy is to perform unauthenticated scans monthly and authenticated scans annually. For FY20, they are trying to do authenticated scans quarterly.

The scan is done based on seed URLs. Netsparker then crawls these URLs looking for issues and additional pages. The scan is time-boxed to 8 hours, so the report will only include what was found within that timeframe.

More information, including contact information is available in our [meeting notes](https://docs.google.com/document/d/1CjtZZxtIi1S31IjEuDBilLgR3gBo7dj1Zgsze-OtVhY/edit).

# Annually

## AU-2 (3) Review Auditable Events

Review the list of Auditable events. Adjust the list based on system changes

In addition to performing this annually, when changes are made to the SSP, the list of Audited Events should be updated if necessary.

## CP-9 Backup testing

A restore from a backup should be performed to confirm documentation and validate working. Ideally this should be a production backup restored into staging. If an emergency restore was done, then that may cover this requirement.

In catalog and inventory, this should be a complete restoration of DB and solr. This could also serve keeping staging data comparable/up to date with prod.

## Vulnerability pen test

The test is initiated by the GSA Scan team and the ISSO. Data.gov is not notified of the specifics of the test. Once the test is complete, the report of any findings should be recorded as issues in [GSA/datagov-incident-response](https://github.com/GSA/datagov-incident-response) and prioritized against existing work based on the issue severity.

## Incident Response Plan test

Our ISSO usually initiates this exercise. This is a table-top exercise where we are given a scenario and run through our [Incident Response Plan](https://docs.google.com/document/d/1kb5cw1gD6VvfBhaH3BA67M2bEMivng44/edit).

[#datagov-devsecops]: https://gsa-tts.slack.com/archives/C2N85536E
[GSA/data.gov]: https://github.com/GSA/data.gov

# Troubleshooting

## Log Review

Utilize [Log review notes](https://github.com/GSA/data.gov/wiki/Log-Review) to understand what ERRORS are expected in logs. 
Add new expected errors to the page above.

## db-solr-sync

When DB-Solr-Sync job reports: `N packages without harvest_object need to be mannually deleted`, you will need to run these commands:

> **Important: Catalog Fetch must be idling**
> Do not perform this action while the harvester (aka `catalog-fetch`) is running.

1. Run "ckan geodatagov harvest-object-relink". This will fix packages that has a good but not current harvest_object_id. 
    - the exact command is: `cf run-task catalog-admin --command "ckan geodatagov db-solr-sync --dryrun" -k 1500M -m 2G`
    - The above command performs a dryrun of the operation. Remove the `--dryrun` flag to perform the actual operation.

2. After this, perform a manual re-run of [`db-solr-sync`](https://github.com/GSA/catalog.data.gov/actions/runs/5958935753/job/16163919184) Github action.

3. The remaining datasets will need to be purged.
4. To do this, run a batch delete using CKANapi.
    - Gather list of datasets without harvest object IDs using the dryrun command above. Format those into a text file with a single pacakge_id per line.
    - Work with Fuhu to run the batch delete script
        - This is temp until he can put  a gist to be run self-service

4. After the above steps are run, the count of running the dryrun task again _should_ be 0.

## AWS login
1. For more info on logging in to AWS, visit this Google Drive document: https://docs.google.com/document/d/1mwASz1SDiGcpbeSTTILrliDsUKzg1mjy2u11JmvFW2k/edit?usp=sharing
