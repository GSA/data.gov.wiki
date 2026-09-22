Before we put a new repository into production:

* The repository should be in the GSA organization
* The repository should have a reasonable name. Historically our repositories start with `datagov-`, but no special prefix is required if the repository holds code useful for other programs and teams. 
* Default to `public` visibility. If not `public`, please document why not in the README.
* [Add `LICENSE`, `CONTRIBUTING`, and `README` files](https://github.com/18F/open-source-policy/blob/master/practice.md#how-to-license-18f-repos) (to support open source reuse of our work).
* Configure a [protected main branch](https://help.github.com/articles/about-protected-branches/) (CM-9).
  * Enable "Require pull request reviews before merging"
  * Enable "Dismiss stale pull request approvals when new commits are pushed"
  * Enable "Require status checks to pass before merging"
  * Enable "Require branches to be up to date before merging"
  * Enable "Do not allow bypassing the above settings"
  * Enable "Require signed commits"
* Configure permissions (CM-3):
  * `Admin` for [`@data-gov-admin`](https://github.com/orgs/GSA/teams/data-gov-admin/members).
  * `Write` for [`@data-gov-dev-team`](https://github.com/orgs/GSA/teams/data-gov-dev-team).
  * `Read` for [`@data-gov-team`](https://github.com/orgs/GSA/teams/data-gov-team/members).
  * Avoid granting permissions to individuals whenever possible so that team changes are reflected across all of our repositories.
* Configure [GitHub actions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository):
  * Enable "Require actions to be pinned to a full-length commit SHA"
  * Select "Require approval for all external contributors" under "Approval for running fork pull request..."
  * Select "Read repository contents and package permissions" under "Workflow permissions"
* Set up CI/CD for changes (CM-3)
* Set up for static code analysis using Snyk if it's a code or configuration repo.
