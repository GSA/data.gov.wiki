Snyk scans and reviews public repositories for free. Since data.gov makes all repositories public by default, this is a useful tool for us to make sure our systems have no security holes.

## Snyk App Setup

The [Snyk site](https://app.snyk.io/org/data.gov/) has a number of useful configurations. We have setup both periodic scans and PR scans for various repositories. We don't scan our CKAN extensions, as the requirements/libraries utilized in those repositories are not shipped to staging or production: only the requirements in [catalog-app](https://github.com/GSA/catalog-app) (to be [catalog.data.gov](https://github.com/GSA/catalog.data.gov)) and [inventory-app](https://github.com/GSA/inventory-app).

All repositories should be have the `GitHub` Integration as seen on the [Projects page](https://app.snyk.io/org/data.gov/projects), except for [datagov-deploy](https://github.com/GSA/datagov-deploy). This repository we were able to mark as open source via the configuration settings, and should not count against private tests.

The [Infrastructure as Code scanning](https://support.snyk.io/hc/en-us/articles/360011018938-Configure-your-integration-to-find-security-issues-in-your-Terraform-files) is still in beta and did not work to setup for [datagov-infrastructure-live](https://github.com/GSA/datagov-infrastructure-live). Could be useful to setup in the future.

## Repository Setup

To integrate a new repository, simply login to Snyk.io and go to the [Projects page](https://app.snyk.io/org/data.gov/projects). Click the `Add Project` button, and select `GitHub`. Search for the correct repository, and then create a new project. Nothing needs to be done on the GitHub side, everything is handled by Snyk.

## Global Settings
There are some global settings in Snyk that may require overriding for specific repositories. All PR's are scanned, but only new issues specific to that PR are raised. This may not be the best for the added repository, so be sure to check inherited settings before finalizing setup.