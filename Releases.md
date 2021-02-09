As we have or are in the process of transitioning to cloud.gov, we will no longer be performing application releases on a regularly scheduled basis. We will still release our static sites on a regular basis - see [release static sites](#Release-static-sites) The `master` branch now will deploy frozen versions of each application via its `fcs` branch. Any security or compliance concerns will be pushed to the application's `fcs` branch and then deployed via datagov-deploy `master`.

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


## Platform Release 

Note: not done with cloud.gov.

### Overview

1. Familiarize yourself with the previous release notes
1. Release static sites
1. Update catalog & inventory dependencies
1. Create the release PR
1. Deploy to sandbox
1. Announce the release
1. Deploy to staging
1. Merge the release PR
1. Deploy to production

### Skim Previous Release's Notes
Familiarize yourself with the previous release notes issue ticket and the threads for the sandbox, staging, and production release threads in #datagov-devsecops. These will be great reference points when you encounter errors.

### Update catalog & inventory dependencies

Both [inventory](https://github.com/GSA/inventory-app) and [catalog](https://github.com/GSA/catalog-app) need to have their dependencies updated. The steps are:

- [inventory updated dependencies](https://github.com/GSA/inventory-app#update-dependencies)
- [catalog update dependencies](https://github.com/GSA/catalog-app#update-dependencies)
- Until the [inventory-next epic](https://github.com/gsa/datagov-deploy/issues/993) is complete, we also need to [update the dependencies for inventory-next](https://github.com/GSA/inventory-app/tree/inventory_ckan_2.8#update-dependencies). Branch to merge into for inventory-next is `inventory_ckan_2.8`

### Create the release PR

Before creating the release PR, you will need to update the requirements for [inventory-app](https://github.com/GSA/inventory-app#docker-compose-commands) and [catalog-app](https://github.com/GSA/catalog-app#workflow). Once those changes (if any) are pushed to master, then the release branch for [GSA/datagov-deploy][datagov-deploy]. `$release_date` is the date specifier for the Sprint e.g. 20191213.

       $ git fetch
       $ git checkout -b release/$release_date origin/develop
       $ git push -u origin HEAD

Next, create a **draft** PR for the release branch into `master` ([example](https://github.com/GSA/datagov-deploy/pull/1165)).


### Validate sandbox in working state
We want to validate that all of [the sandbox sites](https://github.com/GSA/datagov-deploy/wiki/Site-components) are accessible, as well as the [latest deployments from Jenkins](https://ci.sandbox.datagov.us/) all ran smoothly.


### Announce the release

Announce the release in #datagov-devsecops and start a thread for discussion. Make sure to announce the date of the release to make it easier for the next person to find this thread. Keep any announcements or discussion in this thread where possible. This helps to keep everyone on the same page and easily refer back to discussion on past releases.

### Deploy to staging

Deploy the release branch to BSP staging following instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Verify a few items: 
- Manually verify that [all applications](https://github.com/GSA/datagov-deploy/wiki/Site-components) are up and working correctly. 
- Verify MAX.gov authentication is working on applications. 
- Verify on [staging wordpress](https://wordpress-datagov.dev-ocsit.bsp.gsa.gov/wp/wp-admin/plugins.php) that there are no outstanding database migrations (to manually mitigate https://github.com/GSA/datagov-deploy/issues/2446). If there are, run the migrations to validate if process should work on production. Follow [backup process](https://github.com/GSA/datagov-deploy/wiki/www.data.gov#database-dump) for ease of fixing/rollback.

Any fixes for the release should be branched from the release branch and go through the standard PR process. Once the release PR contains all fixes and has been reviewed, it should be merged to master.


### Merge the release PR

Once all release fixes have been reviewed and merged to the release branch, update the draft PR to ready for review. Ping in the release thread on Slack for a reviewer. All work has already been reviewed at least once before, so an in-depth review is not necessary. The reviewer should looking for any changes that _shouldn't_ be included in the release, or for any changes that might include special rollout procedures (e.g. a PHP upgrade would require coordination with the platform releasing the updated PHP version).


### Deploy to production

Deploy the master branch to BSP production following instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Manually verify that all applications are up and working correctly. Verify that MAX.gov authentication is working on all applications.

If any changes were made to the release branch throughout the deployment process, then create a back-merge PR into develop. [Example](https://github.com/GSA/datagov-deploy/pull/1566)


Congratulations!

If any additional fixes are necessary, they should be created as hotfixes.

### Rollback Changes

If at anytime during the release to production, you need to roll back changes follow these steps:

1. Revert the changes via [github](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/reverting-a-pull-request)
1. This creates a new branch. Run `git checkout <your-revert-branch-name>`
1. Run `git pull` just to make sure you have all the changes you need
1. Follow the initial steps under [datagov-deploy usage](https://github.com/GSA/datagov-deploy/wiki/Operation-and-Maintenance-Responsibilities#reboot-notifications-ad-hoc-email)
1. Run the [ansible playbook for the affected application(s)](https://github.com/GSA/datagov-deploy#application-playbooks)
1. Check that all systems back to functioning



[datagov-deploy]: https://github.com/GSA/datagov-deploy