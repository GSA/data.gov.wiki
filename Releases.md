We release to production at the end of every sprint (usually the last Wednesday). There are a few steps that need to happen in order to release.


## Overview

1. Announce the release in #datagov-devsecops and start a thread for discussion.
1. Release individual applications as applicable. If the diffs are empty, no release is necessary. A PR should be created with title "Release <sprint-ending-date>" e.g. Release 20191129. Have a team member review the PR and merge it.
   - [GSA/catalog-app](https://github.com/GSA/catalog-app/compare/master...develop)
   - [GSA/inventory-app](https://github.com/GSA/inventory-app/compare/master...develop)
   - [GSA/project-open-data-dashboard](https://github.com/GSA/project-open-data-dashboard/compare/master...develop)
   - [GSA/open311-simple-crm](https://github.com/GSA/open311-simple-crm/compare/master...develop)
   - [GSA/datagov-wp-boilerplate](https://github.com/GSA/datagov-wp-boilerplate/compare/master...develop)
   - [GSA/resources.data.gov](https://github.com/GSA/datagov-wp-boilerplate/compare/master...develop)
   - [GSA/data-strategy](https://github.com/GSA/data-strategy/compare/master...develop)
   - [GSA/us-data-federation](https://github.com/GSA/us-data-federation/compare/master...develop)
   - [GSA/sdg-indicators](https://github.com/GSA/sdg-indicators/compare/master...develop)
1. Test the `develop` branch of [GSA/datagov-deploy][datagov-deploy] in the ci sandbox environment. _TODO: this should be unnecessary with [Continuous Deployment](https://github.com/GSA/datagov-deploy/issues/1004), since the `develop` branch would have automatically been deployed already._
1. Create the release branch for [GSA/datagov-deploy][https://github.com/GSA/datagov-deploy).

       $ git fetch
       $ git checkout -b release/$(date +%Y%m%d) origin/develop
       $ git push -u origin HEAD

1. Create the release PR for GSA/datagov-deploy. Use `master` as the base branch.
1. Deploy the release branch to BSP staging. Manually verify that all applications are up and working correctly. Verify MAX.gov authentication is working on applications. Any fixes for the release should be branched from the release branch and go through the standard PR process. Once the release PR contains all fixes and has been reviewed, it should be merged to master.
1. Deploy the master branch to BSP production. Manually verify that all applications are up and working correctly. Verify that MAX.gov authentication is working on all applications.
1. If any additional fixes are necessary, they should be created as hotfixes.


[datagov-deploy]: https://github.com/GSA/datagov-deploy