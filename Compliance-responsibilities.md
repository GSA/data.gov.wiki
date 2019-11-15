As part of Data.gov's Authority to Operate (ATO), there are a number of responsibilities that we are responsible for. This page documents those responsibilities as well as processes in how to perform those responsibilities. Not only is it useful to have a single place where our processes are documented, but it also helps us provide evidence for self-assessments and audits.

## Ad-hoc/daily


## Weekly

### AU-? Log auditing (weekly)

Review the system and application logs for the Data.gov platform and look for any evidence of "suspicious activity identified within the user activity log".

From the jumpbox:

```
$ dsh -g all -M sudo shuf -n 100 /var/log/auth.log | sort | less
$ dsh -g all -M sudo shuf -n 100 /var/log/audit/audit.log | sort | less
$ dsh -g dashboard-web -g crm-web -g wordpress-web -M sudo shuf -n 100 /var/log/nginx/error.log | sort | less
$ dsh -g inventory-web-v1 -M sudo shuf -n 100 /var/log/inventory/ckan.error.log | sort | less
$ dsh -g catalog-web-v1 -g inventory-web-v1 -M sudo shuf -n 100 /var/log/ckan/ckan.error.log | sort | less
```

Record that the review was performed in our [audit log](https://www.google.com/url?q=https://docs.google.com/spreadsheets/d/1z6lqmyNxC7s5MiTt9f6vT41IS2DLLJl4HwEqXvvft40/edit%23gid%3D0&sa=D&ust=1570979638638000&usg=AOvVaw1mWR7sFLbyS53UfN7gb1hA). If there you find any suspicious activity, follow the [Incident Response Plan](https://docs.google.com/document/d/1NMs4I4eHyZsgArjjhaO4MHRzL3Mn4kK3rPAr4XMfyJ0/edit).

## Monthly


## Annually

### AU-2 (3) Review Auditable Events

Review the list of Auditable events. Adjust the list based on system changes

In addition to performing this annually, when changes are made to the SSP, the list of Audited Events should be updated if necessary.


### CP-9 Backup testing (annually)


### Incident Response Plan test (annually)

Our ISSO usually initiates this exercise. This is a table-top exercise where we are given a scenario and run through our [Incident Response Plan](https://docs.google.com/document/d/1kb5cw1gD6VvfBhaH3BA67M2bEMivng44/edit).

The next test is scheduled for Tuesday, Nov 19, 2019.