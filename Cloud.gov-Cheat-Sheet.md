# Cloud.gov Cheat Sheet
Helpful resources:
- https://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#VCAP-APPLICATION
- https://logs.fr.cloud.gov
- https://dashboard.fr.cloud.gov


To [login to cloud.gov](https://cloud.gov/docs/getting-started/setup/#set-up-the-command-line), enter `cf login -a api.fr.cloud.gov --sso`

To set the organization and space to development, use `cf target -o gsa-datagov -s development`

To test jq queries against a json services variable, you can get the json list of services by running `cf env {{app_name}}`. Then, copy the relevant JSON and use [this thread](https://stackoverflow.com/questions/23929235/multi-line-string-with-extra-space-preserved-indentation) to paste the command into your local command line variable: 

```
read -r -d '' VCAP_SERVICES << EOM
[[copy-pasted from previous command]]
EOM
```

Now, you can run test jq queries as the server will be running.


#### Attaching to your app via ssh

You can read more details in the [cloud.gov docs](https://cloud.gov/docs/management/using-ssh/).

- First make sure that you're able to ssh via `cf ssh-enabled <your-app-name>`
- If it's enabled then run `cf ssh <your-app-name>`
- Activate your application's environment by running `/tmp/lifecycle/shell`

You're ready to go!


## Deployment

cf CLI v7 includes the `push --strategy rolling` for [rolling deployment](https://docs.cloudfoundry.org/devguide/deploy-apps/rolling-deploy.html). This performs a zero-downtime deployment for you following [blue-green deployment](https://docs.cloudfoundry.org/devguide/deploy-apps/blue-green.html).

Occasionally, the new version is unhealthy. While the old healthy application will continue to serve traffic you must manually rollback by cancelling the deployment.

    $ cf cancel-deployment <app-name>

### Deployment via GitHub Actions

The easiest way to deploy, and to validate your PR will deploy as expected, is to comment out the if statement in the `.github/workflows/commit.yml` that looks like `if: github.ref == 'refs/heads/develop'`. This will then deploy your changes on any commit to that branch. You can then watch the deployment run via the github actions logs, or through your own command line via `cf logs ${app_name}`. If you need to rapidly iterate and need to skip tests for some reason, you can comment that out too. **Make sure all PR's are checked for this change, and do not merge if this change is in place!**

## Space organization

We have four spaces:

- management
- development
- staging
- prod

Each space should have a ci-deployer service.

    $ cf create-service cloud-gov-service-account space-deployer ci-deployer

Each repository should create their own deployer key.

    $ cf create-service-key ci-deployer inventory-deployer

View the username and password to add as a CI secret for deploying.

    $ cf service-key ci-deployer inventory-deployer