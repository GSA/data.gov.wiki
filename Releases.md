We release to production at the end of every sprint (usually the last Tuesday/Wednesday). There are a few steps that need to happen in order to release.

The platform release includes deployment of the individual applications. If you only want to release a single application, jump to [application release](#application-release).


## Platform release

### Overview

1. Familiarize yourself with the previous release notes
1. Release static sites
1. Create the release PR
1. Deploy to sandbox
1. Announce the release
1. Deploy to staging
1. Merge the release PR
1. Deploy to production

### Skim Previous Release's Notes
Familiarize yourself with the previous release notes issue ticket and the threads for the sandbox, staging, and production release threads in #datagov-devsecops. These will be great reference points when you encounter errors.

### Release static sites

Data.gov maintains a handful of static websites that are hosted on [Federalist](https://federalist.18f.gov/) and are released outside of the platform deploy. Their deployment is controlled entirely by GitHub branches. In order to release, just create a PR from `develop` -> `master`, have a team member approve, and merge the PR.

   - [GSA/resources.data.gov](https://github.com/GSA/resources.data.gov/compare/master...develop)	
   - [GSA/data-strategy](https://github.com/GSA/data-strategy/compare/master...develop)	
   - [GSA/us-data-federation](https://github.com/GSA/us-data-federation/compare/master...develop)	
   - [GSA/sdg-indicators](https://github.com/GSA/sdg-indicators/compare/master...develop)


### Create the release PR

Before creating the release PR, you will need to create a PR for inventory-app and catalog-app. You will need to validate that master is in a working state for both by running `make test`. Once that is validated, use `make requirements` to update the production requirements file ([validate that the new file is correct in respect to `repoze` library!](https://github.com/GSA/inventory-app#docker-compose-commands)). Make a PR with those changes into master.

Once those 2 PR's are created (can ignore if no changes occurred), then create the release branch for [GSA/datagov-deploy][datagov-deploy]. `$release_date` is the date specifier for the Sprint e.g. 20191213.

       $ git fetch
       $ git checkout -b release/$release_date origin/develop
       $ git push -u origin HEAD

Next, create a **draft** PR for the release branch. Use `master` as the base branch ([example](https://github.com/GSA/datagov-deploy/pull/1165)).


### Deploy to sandbox

Follow the deploy instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage) in the ci [sandbox environment](https://github.com/GSA/datagov-deploy#environments). You will use the release branch that you just created. If any fixes are necessary, create PRs against the release branch and have them reviewed through the normal review process.

_TODO: this should be unnecessary with [Continuous Deployment](https://github.com/GSA/datagov-deploy/issues/1004), since the `develop` branch would have automatically been deployed already._

The actual command to deploy to sandbox is slightly different than the BSP environments. The Inventory app is not in a fully working state, so we run a subset of playbooks. See issues [#1552](https://github.com/GSA/datagov-deploy/issues/1552) [#1061](https://github.com/gsa/datagov-deploy/issues/1061)

    $ ansible-playbook --inventory inventories/ci --limit '!inventory-2-8-web1tf.internal.ci.datagov.us' common.yml dashboard-web.yml catalog.yml datagov-web.yml


### Announce the release

Announce the release in #datagov-devsecops and start a thread for discussion. Make sure to announce the date of the release to make it easier for the next person to find this thread. Keep any announcements or discussion in this thread where possible. This helps to keep everyone on the same page and easily refer back to discussion on past releases.

### Deploy to staging

Deploy the release branch to BSP staging following instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Manually verify that all applications are up and working correctly. Verify MAX.gov authentication is working on applications. Any fixes for the release should be branched from the release branch and go through the standard PR process. Once the release PR contains all fixes and has been reviewed, it should be merged to master.


### Merge the release PR

Once all release fixes have been reviewed and merged to the release branch, update the draft PR to ready for review. Ping in the release thread on Slack for a reviewer. All work has already been reviewed at least once before, so an in-depth review is not necessary. The reviewer should looking for any changes that _shouldn't_ be included in the release, or for any changes that might include special rollout procedures (e.g. a PHP upgrade would require coordination with the platform releasing the updated PHP version).


### Deploy to production

Deploy the master branch to BSP production following instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Manually verify that all applications are up and working correctly. Verify that MAX.gov authentication is working on all applications.

If any changes were made to the release branch throughout the deployment process, then create a back-merge PR into develop. [Example](https://github.com/GSA/datagov-deploy/pull/1566)

Congratulations!

If any additional fixes are necessary, they should be created as hotfixes.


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