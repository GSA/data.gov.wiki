As part of Data.gov's Authority to Operate (ATO), there are a number of responsibilities that we are responsible for. This page documents those responsibilities as well as processes in how to perform those responsibilities. Not only is it useful to have a single place where our processes are documented, but it also helps us provide evidence for self-assessments and audits.


## AU-? Log auditing (weekly)

Review the system and application logs for the Data.gov platform and look for any evidence of "suspicious activity identified within the user activity log".

From the jumpbox:

```
$ dsh -g all -M sudo cat /var/log/auth.log | less
$ dsh -g all -M sudo cat /var/log/audit/audit.log | less
$ dsh -g dashboard-web -g crm-web -g wordpress-web -M sudo cat /var/log/nginx/error.log | less
$ dsh -g catalog-web -g inventory-web -M sudo cat /var/log/apache2/ckan.error.log | less
```


## CP-9 Backup testing (annually)

