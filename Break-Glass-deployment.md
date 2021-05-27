Data.gov application deployments are handled by our [Jenkins](https://ci-datagov.mgmt-ocsit.,bsp.gsa.gov). Any commits to the designated branches will be picked up by CI/CD pipeline and sent on their ways to production servers. This process might take up to a few hours to complete depending on the state of each components along the way. In some rare occasions, some committed changes needs to be made live right away, which we considered a Break Glass scenario, here are the steps to get it done:

1. Log into [Jenkins](https://ci-datagov.mgmt-ocsit.bsp.gsa.gov), stop all ongoing jobs and pending jobs for the application you are working on, as well as the overall `deploy-ci-platform-mb`.
2. Make your changes into the designated branch (mostly FCS) by going through normal Pull Request process.
3. Follow these steps to run Ansible playbooks to get your changes deployed.
4. Log into Jenkins and make sure the next Jenkins job is (will be) the job initiated by the approved PR.

These steps are necessary to prevent any ongoing or pending jobs deploy outdated code into the application and override your Break Glass deployment.