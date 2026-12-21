# Sync Production Data to Staging

Use this procedure to replace the staging database and OpenSearch index with data from production.

> [!WARNING]
> This procedure deletes the existing staging database. Announce the sync in Slack and allow users time to respond before proceeding.

## Before you begin

- Confirm that you have access to both the `prod` and `staging` cloud.gov spaces.
- Use the production database's storage size for the staging service. Check the current usage in [cloud.gov logs](https://logs.fr.cloud.gov/) and confirm the production service plan with `cf` if needed.
- The staging plan may be one level lower than the production plan to reduce cost.
- Replace `YYYYMMDD` in the commands below with the current date. Keep the same backup filename for both the backup and restore steps.

## 1. Create the staging database

Switch to the staging space and create a new database service. This can take up to an hour.

```bash
cf t -s staging
cf create-service aws-rds xlarge-gp-psql-replica datagov-harvest-db-new -c '{"storage": 400}'
```

Bind the new service to the staging applications:

```bash
cf bind-service backup-manager datagov-harvest-db-new
cf bind-service datagov-harvest datagov-harvest-db-new
cf bind-service backup-catalog datagov-harvest-db-new
```

## 2. Back up the production database

Switch to the production space and create the backup. The task may take time, depending on the database size.

```bash
cf t -s prod
cf run-task backup-manager \
  --name "backup" \
  --command "backup psql datagov-harvest-db harvest-db-YYYYMMDD-prod.gz"
```

## 3. Restore the backup to staging

Switch to staging and restore the production backup into the new database.

```bash
cf t -s staging
cf run-task backup-manager \
  --name "restore" \
  --command "PG_RESTORE_OPTIONS='--no-acl' restore psql datagov-harvest-db-new harvest-db-YYYYMMDD-prod.gz"
```

## 4. Modify real email addresses

We do not want to harvest reports go to agency users. Follow [this step](https://github.com/GSA/datagov-harvester/tree/main/scripts/ckan_migration#post-migration) to modify all non-gsa emails. 


## 5. Replace the staging database

Delete the existing staging database, rename the restored database to the original service name, and restart the applications that use it.

```bash
cf t -s staging
cf delete-service datagov-harvest-db
cf rename-service datagov-harvest-db-new datagov-harvest-db
cf restart backup-manager
cf restart datagov-harvest
cf restart backup-catalog
```

## 6. Synchronize OpenSearch

Run the [Synchronize OpenSearch Index workflow](https://github.com/GSA/datagov-harvester/actions/workflows/synchronize_opensearch_index.yml):

- **Command:** `search compare --force-update`
- **CF environment:** `staging`
