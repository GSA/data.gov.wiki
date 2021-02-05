As we have or are in the process of transitioning to cloud.gov, we will no longer be performing application releases on a regularly scheduled basis. We will still release our static sites on a regular basis - see [release static sites](#Release-static-sites) The `master` branch now will deploy frozen versions of each application via its `fcs` branch. Any security or compliance concerns will be pushed to the application's `fcs` branch and then deployed via `master`.

For security and compliance changes, it's preferred that you only re-deploy the vulnerable application. See [application release](#application-release) for the proper steps. 

### Release static sites

Data.gov maintains a handful of static websites that are hosted on [Federalist](https://federalist.18f.gov/) and are released outside of the platform deploy. Their deployment is controlled entirely by GitHub branches. In order to release, just create a PR from `develop` -> `master`, have a team member approve, and merge the PR.

   - [GSA/resources.data.gov](https://github.com/GSA/resources.data.gov/compare/master...develop)	
   - [GSA/us-data-federation](https://github.com/GSA/us-data-federation/compare/master...develop)	
   - [GSA/sdg-indicators](https://github.com/GSA/sdg-indicators-usa/compare/master...develop)


## Application release

Instead of releasing the entire platform, you can also release an application as a one-off. If there is a security or compliance fix, we may release an application once the change is merged instead of waiting for the platform deploy at the end of the sprint.

1. Deploy to sandbox
1. Announce the release
1. Deploy to staging
1. Deploy to production


### Deploy to sandbox

Deploy to the sandbox environment. Instructions for deploying are provided in [datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Instead of running the `site.yml` playbook which deploys the entire platform, you only need to run the appropriate [application playbook](https://github.com/GSA/datagov-deploy#application-playbooks).

Once deployed, verify with manual testing the application is up and working correctly. If any fixes are necessary, submit them as PRs.


### Announce the release

Let the team know you are releasing the application in the release thread.


### Deploy to staging

Deploy to staging, following the same deploy instructions as before. Verify the application is up. If any hosts were down during the deploy, open an issue to track this. When the host recovers, we should deploy the latest software to it immediately to avoid any mismatched versions in service.


### Deploy to production

Deploy to production, following the same deploy instructions as before. Verify the application is up. If any hosts were down during the deploy, open an issue to track this. When the host recovers, we should deploy the latest software to it immediately to avoid any mismatched versions in service.

Congratulations!


[datagov-deploy]: https://github.com/GSA/datagov-deploy