As part of day-to-day operation of Data.gov, there are many Operation and Maintenance (O&M) responsibilities. This pages documents the cadence of these tasks, as well as how to perform them. Where possible, we should make these tasks _notification driven_, meaning that the system generates a notification when an action is necessary, and instructions the operator on how to perform the action.


## Compliance responsibilities

As part of Data.gov's Authority to Operate (ATO), there are a number of additional responsibilities that we include in Operation & Maintenance. Not only is it useful to have a single place where our compliance processes are documented, but it also helps us document and provide evidence for self-assessments and audits.

Compliance responsibilities should mark the control that is being addressed and include any information on how to provide evidence that the control is being met e.g. how to generate a screenshots or a link to evidence we've used in the past.


## Ad-hoc/daily

### Responding to technical support issues (ad-hoc email)

Inbound requests from the public are sent to datagov@. The customer support folks manage and respond to these requests. When a technical fix or response is needed it is escalated to datagovhelp@ where the Operations and Maintenance (O&M) point of contact should triage the request.


### Triaging system alerts (ad-hoc email)
### Host notifications (ad-hoc email)
### Reboot notifications (ad-hoc email)
### WordPress broken links report (daily email report)
### Harvest job report (daily email report)
### Dedupe report (daily email report)
### Bug bounty report (ad-hoc email)
### Update notifications (slack #datagov-notifications)


## Weekly

### AU-6 Log auditing

Review the system and application logs for the Data.gov platform and look for any evidence of "suspicious activity identified within the user activity log".

From the jumpbox:

```
$ dsh -g all -M sudo shuf -n 100 /var/log/auth.log | sort | less
$ dsh -g all -M sudo shuf -n 100 /var/log/audit/audit.log | sort | less
$ dsh -g dashboard-web -g crm-web -g wordpress-web -M sudo shuf -n 100 /var/log/nginx/error.log | sort | less
$ dsh -g inventory-web-v1 -M sudo shuf -n 100 /var/log/inventory/ckan.error.log | sort | less
$ dsh -g catalog-web-v1 -g inventory-web-v1 -M sudo shuf -n 100 /var/log/ckan/ckan.error.log | sort | less
```

Record that the review was performed in our [audit log](https://docs.google.com/spreadsheets/d/1z6lqmyNxC7s5MiTt9f6vT41IS2DLLJl4HwEqXvvft40/edit). If there you find any suspicious activity, follow the [Incident Response Plan](https://docs.google.com/document/d/1kb5cw1gD6VvfBhaH3BA67M2bEMivng44/edit).

### Nessus host scan (report from ISSO)

## Monthly

### System inventory check (report from ISSO)

### NetSparker compliance scan (report from ISSO)

## Annually

### AU-2 (3) Review Auditable Events

Review the list of Auditable events. Adjust the list based on system changes

In addition to performing this annually, when changes are made to the SSP, the list of Audited Events should be updated if necessary.


### CP-9 Backup testing

### Vulnerability pen test

The test is initiated by the GSA Scan team and the ISSO. Data.gov is not notified of the specifics of the test. Once the test is complete, the report of any findings should be recorded as issues in [GSA/datagov-incident-response](https://github.com/GSA/datagov-incident-response) and prioritized against existing work based on the issue severity.

The last pen test was performed in October 2019.


### Incident Response Plan test

Our ISSO usually initiates this exercise. This is a table-top exercise where we are given a scenario and run through our [Incident Response Plan](https://docs.google.com/document/d/1kb5cw1gD6VvfBhaH3BA67M2bEMivng44/edit).

The next test is scheduled for Friday, Nov 22, 2019.