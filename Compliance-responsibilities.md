As part of Data.gov's Authority to Operate (ATO), there are a number of responsibilities that we are responsible for. This page documents those responsibilities as well as processes in how to perform those responsibilities. Not only is it useful to have a single place where our processes are documented, but it also helps us provide evidence for self-assessments and audits.


## AU-? Log auditing (weekly)

Review the system and application logs for the Data.gov platform and look for any evidence of "suspicious activity identified within the user activity log".

From the jumpbox:

```
$ dsh -g all -M sudo shuf -n 100 /var/log/auth.log | sort | less
$ dsh -g all -M sudo shuf -n 100 /var/log/audit/audit.log | sort | less
$ dsh -g dashboard-web -g crm-web -g wordpress-web -M sudo shuf -n 100 /var/log/nginx/error.log | sort | less
$ dsh -g catalog-web-v1 -g inventory-web-v1 -M sudo shuf -n 100 /var/log/apache2/ckan.error.log | sort | less
```


## CP-9 Backup testing (annually)

