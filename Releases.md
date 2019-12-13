We release to production at the end of every sprint (usually the last Wednesday). There are a few steps that need to happen in order to release.

As part of platform release, we will release the applications individually. If you only want to release a single application, jump to [application release](#application-release).


## Platform release

### Overview

1. Create the release PR
1. Release the individual applications
1. Deploy to sandbox
1. Announce the release
1. Deploy to staging
1. Merge the release PR
1. Deploy to production


### Create the release PR

Create the release branch for [GSA/datagov-deploy][datagov-deploy]. `$release_date` is the date specifier for the Sprint e.g. 20191213.

       $ git fetch
       $ git checkout -b release/$release_date origin/develop
       $ git push -u origin HEAD

Next, create a **draft** PR for the release branch. Use `master` as the base branch ([example](https://github.com/GSA/datagov-deploy/pull/1165)).


### Release the individual applications

Release individual applications as applicable. If the diffs are empty, no release is necessary. A PR should be created with title "Release \<sprint-ending-date\>" e.g. Release 20191129. Link to the [datagov-deploy] release PR for tracking.

Using a release branch (e.g. `release/20191129`) is optional, since there are usually only a few commits per app. You may use a release branch at your discretion.

   - [GSA/catalog-app](https://github.com/GSA/catalog-app/compare/master...develop)
   - [GSA/inventory-app](https://github.com/GSA/inventory-app/compare/master...develop)
   - [GSA/project-open-data-dashboard](https://github.com/GSA/project-open-data-dashboard/compare/master...develop)
   - [GSA/open311-simple-crm](https://github.com/GSA/open311-simple-crm/compare/master...develop)
   - [GSA/datagov-wp-boilerplate](https://github.com/GSA/datagov-wp-boilerplate/compare/master...develop)
   - [GSA/resources.data.gov](https://github.com/GSA/resources.data.gov/compare/master...develop) (deployed automatically via Federalist)
   - [GSA/data-strategy](https://github.com/GSA/data-strategy/compare/master...develop) (deployed automatically via Federalist)
   - [GSA/us-data-federation](https://github.com/GSA/us-data-federation/compare/master...develop) (deployed automatically via Federalist)
   - [GSA/sdg-indicators](https://github.com/GSA/sdg-indicators/compare/master...develop) (deployed automatically via Federalist)

Have a team member review the PR and merge it. Note that the applications will be deployed as part of the platform, so running individual Ansible playbooks is not necessary at this step.

Application PRs should be merged before continuing although it is okay if we want to finish the platform release and come back to one of the applications later. Discuss with the team in Slack and make a note in the [datagov-deploy] PR.


### Deploy to sandbox

Follow the deploy instructions in [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy#usage) in the ci [sandbox environment](https://github.com/GSA/datagov-deploy#environments). You will use the release branch that you just created. If any fixes are necessary, create PRs against the release branch and have them reviewed through the normal review process.

_TODO: this should be unnecessary with [Continuous Deployment](https://github.com/GSA/datagov-deploy/issues/1004), since the `develop` branch would have automatically been deployed already._


### Announce the release

Announce the release in #datagov-devsecops and start a thread for discussion. Keep any announcements or discussion in this thread where possible. This helps to keep everyone on the same page and easily refer back to discussion on past releases.


### Deploy to staging

Deploy the release branch to BSP staging. Manually verify that all applications are up and working correctly. Verify MAX.gov authentication is working on applications. Any fixes for the release should be branched from the release branch and go through the standard PR process. Once the release PR contains all fixes and has been reviewed, it should be merged to master.


### Merge the release PR

Once all release fixes have been reviewed and merged to the release branch, update the draft PR to ready for review. Ping in the release thread on Slack for a reviewer. All work has already been reviewed at least once before, so an in-depth review is not necessary. The reviewer should looking for any changes that _shouldn't_ be included in the release, or for any changes that might include special rollout procedures (e.g. a PHP upgrade would require coordination with the platform releasing the updated PHP version).


### Deploy to production

Deploy the master branch to BSP production. Manually verify that all applications are up and working correctly. Verify that MAX.gov authentication is working on all applications.

Congratulations!

If any additional fixes are necessary, they should be created as hotfixes.


## Application release

Instead of releasing the entire platform, you can also release an application as a one-off. If there is a security or compliance fix, we may release an application once the change is merged instead of waiting for the platform deploy at the end of the sprint.

1. Create the release PR
1. Deploy to sandbox
1. Merge the release PR
1. Announce the release
1. Deploy to staging
1. Deploy to production


### Create the release PR

For each application, we start with a PR merging the `develop` branch to `master`. Ping (@-here) in #datagov-devsecops for a request to review the PR. All work has already been reviewed, so an in-depth review is not necessary. The reviewer should looking for any changes that _shouldn't_ be included in the release, or for any changes that might include special rollout procedures (e.g. a PHP upgrade would require coordination with the platform releasing the updated PHP version).


### Deploy to sandbox

Deploy to the sandbox environment. Instructions for deploying are provided in [datagov-deploy](https://github.com/GSA/datagov-deploy#usage). Instead of running the `site.yml` playbook which deploys the entire platform, you only need to run the appropriate [application playbook](https://github.com/GSA/datagov-deploy#application-playbooks).

Once deployed, verify with manual testing the application is up and working correctly. If any fixes are necessary, submit them as PRs.


### Merge the release PR

Once everything is deploying successfully and verified, you can merge the release PR.


### Announce the release

Let the team know you are releasing the application in the release thread.


### Deploy to staging

Deploy to staging, following the same deploy instructions as before. Verify the application is up.


### Deploy to production

Deploy to production, following the same deploy instructions as before. Verify the application is up.

Congratulations!


[datagov-deploy]: https://github.com/GSA/datagov-deploy