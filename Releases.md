As we have or are in the process of transitioning to cloud.gov, we will no longer be performing application releases on a regularly scheduled basis. We will still release our static sites on a regular basis - see [release static sites](#Release-static-sites) The `master` branch now will deploy frozen versions of each application via its `fcs` branch. Any security or compliance concerns will be pushed to the application's `fcs` branch and then deployed via datagov-deploy `master`.

For security and compliance changes, it's preferred that you only re-deploy the vulnerable application. See [application release](#application-release) for the proper steps. 

## Release static sites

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


## Platform Release 

Note: not done with cloud.gov.

### Overview

1. Familiarize yourself with the previous release notes
1. Create and merge the release PR
1. Wait...
1. Verify the deploy

### Skim Previous Release's Notes
Familiarize yourself with the previous release notes issue ticket and the threads for the sandbox, staging, and production release threads in #datagov-devsecops. These will be great reference points when you encounter errors.


### Create the release PR

Create the release branch for [GSA/datagov-deploy][datagov-deploy]. `$release_date` is the date specifier for the Sprint e.g. 20191213.

       $ git fetch
       $ git checkout -b release/$release_date origin/develop
       $ git push -u origin HEAD

Next, create a PR for the release branch into `master` ([example](https://github.com/GSA/datagov-deploy/pull/1165)).

Once merged, [Jenkins](https://ci-datagov.mgmt-ocsit.bsp.gsa.gov/) will pick up any changes on `master` and start a deploy. The deploy rolls out to staging -> production -> mgmt which can take a few hours.


### Verify the deploy

Verify a few items: 
- Manually verify that [all applications](https://github.com/GSA/datagov-deploy/wiki/Site-components) are up and working correctly. 
- Verify MAX.gov authentication is working on applications. 
- Verify on [staging wordpress](https://wordpress-datagov.dev-ocsit.bsp.gsa.gov/wp/wp-admin/plugins.php) that there are no outstanding database migrations (to manually mitigate https://github.com/GSA/datagov-deploy/issues/2446). If there are, run the migrations to validate if process should work on production. Follow [backup process](https://github.com/GSA/datagov-deploy/wiki/www.data.gov#database-dump) for ease of fixing/rollback.

Congratulations!

If any additional fixes are necessary, they should be created as hotfixes, following the normal PR process.


### Rollback Changes

If at anytime during the release to production, you need to roll back changes follow these steps:

1. Revert the changes via [github](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/reverting-a-pull-request)
1. This creates a new branch. Run `git checkout <your-revert-branch-name>`
1. Run `git pull` just to make sure you have all the changes you need
1. Follow the initial steps under [datagov-deploy usage](https://github.com/GSA/datagov-deploy/wiki/Operation-and-Maintenance-Responsibilities#reboot-notifications-ad-hoc-email)
1. Run the [ansible playbook for the affected application(s)](https://github.com/GSA/datagov-deploy#application-playbooks)
1. Check that all systems back to functioning



[datagov-deploy]: https://github.com/GSA/datagov-deploy