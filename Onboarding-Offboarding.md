Welcome! This document describes the onboarding/offboarding process for new
team members on Data.gov. You’ll learn mostly from pairing and interaction with
your teammates but here are some handy resources to get you started.

We’ll create a GitHub issue to track your onboarding tasks which will get you
access to all accounts and resources you’ll need for day to day work.

## Reading List

Team members are required to read these. In some cases they describe essential processes of Data.gov required by law.

- [Code of Conduct](https://github.com/GSA/open-source-policy/blob/master/CODE_OF_CONDUCT.md)
- [CONTRIBUTING](https://github.com/GSA/datagov-deploy/blob/develop/CONTRIBUTING.md)
- [Data.gov Account Management policy](https://docs.google.com/document/d/1ipn-RX2Py1-jAAI_dbc6OdrK1j4Z8jKaya9C8RPyDa4/edit)
- [System Security Plan FY19](https://drive.google.com/a/gsa.gov/file/d/110hUAi5gmJ5sGMkNMWefssQBOKhn2wLx/view?usp=drive_open)
- [Data.gov Incident Response procedures](https://github.com/GSA/datagov-incident-response/blob/master/README.md)


## Resources
- [18F Handbook](https://handbook.18f.gov/) contains useful information about TTS, how we work, and tools we use.
- [datagov-deploy](https://github.com/GSA/datagov-deploy) is our primary GitHub repository.
- The [Runbook](https://github.com/GSA/datagov-deploy/wiki/Runbook) describes common actions and procedures for the operation of Data.gov.
- [Kanban board](https://app.zenhub.com/workspaces/datagov-devsecops-579a2532d1d6ea9c3fcf5cfa/board) used for planning and tracking work.
- [Data.gov Team Drive](https://drive.google.com/drive/folders/0AMRwhrSyJ5R4Uk9PVA) is the main drive we use for sharing non-sensitive documents.
- [CKAN Mutli-tenant Drive](https://drive.google.com/drive/folders/0ALb0g1S27SJPUk9PVA) used for the CKAN multi-tenant (ckan-cloud) project.
- [Data.gov DevSecOps Drive](https://drive.google.com/drive/folders/1Ac1dUmzTLTsDv8A8TSyLzrXo1a7hm4NF).
- [System Security Plans](https://drive.google.com/drive/folders/1lKAkvdCcXDxxoLFkHS5rBmXVk-wiekUx) contains our official versions of past and present SSPs.
- [Data.gov Account Management repository](https://github.com/GSA/datagov-account-management) used to track account requests for Data.gov components.
- [Data.gov Incident Response repository](https://github.com/GSA/datagov-incident-response) for tracking sensitive work including vulnerabilities, incidents, and bug bounty reports.
- [resources.data.gov](https://resources.data.gov) is a repository of resources for agencies running enterprise data inventories.
- [Data.gov GitHub Repositories](https://github.com/orgs/GSA/teams/data-gov-admin/repositories) and [Dependency spreadsheet](https://docs.google.com/spreadsheets/d/1zXQ7tdXxKLXyFYFRN8BxgfqqxpklrmFctCbxXXP5tAQ/edit) track our many GitHub repositories.
- [How to get your open data on Data.gov](https://digital.gov/resources/how-to-get-your-open-data-on-data-gov/) describes how agencies get the data onto data.gov.
- Summary of the [Open Government Data Act](https://docs.google.com/document/d/1HYAyuLr4PqZpeBMI15QDBFzh_eQ5vjH0X_pBQljmeBY/view).
- Summary of the [Geospatial Data Act](https://docs.google.com/document/d/1qXg4i87m84_nxnzbHluwPhYbeAYjnXnN0BWdm0DgnFo/edit).
- [CKAN 2.3 documentation](https://docs.ckan.org/en/ckan-2.3.5/).
- [Geoplatform.gov](https://www.geoplatform.gov/) run by FGDC.
- [Contact information](https://docs.google.com/spreadsheets/d/1Z9Zpr1mpx-65i_fH2VTbVofPtidpLZs5cnkO0Jz53Vc/edit#gid=0) for partner teams related to the operation of Data.gov.
- Ongoing [Retrospectives](https://docs.google.com/document/d/16tJ3f-NgZJcAVtmkvK8bI45JDMhwQKJG9RaR4HD-28U/edit) notes.
- [TTS Vulnerability Disclosure policy](https://18f.gsa.gov/vulnerability-disclosure-policy/).
- [Bug Bounty](https://github.com/18F/bug-bounty/blob/master/project-instructions.md) instructions describe how to administer the bug bounty program.


## Checklists

These checklists should be copied to a GitHub issue for each
onboarding/offboarding action.

### Onboarding

[Create an issue for onboarding](https://github.com/GSA/datagov-deploy/issues/new?title=[Onboarding]+for+email-of-team-member) and paste in this content:

```
Welcome! [The Onboarding wiki](https://github.com/GSA/datagov-deploy/wiki/Onboarding-Offboarding) describes the onboarding process for new team members on Data.gov. You’ll learn mostly from pairing and interaction with your teammates but these are some handy resources to get you started.

Below are the tasks that will drive the onboarding process.

### Tasks for admin or onboarding buddy

- [ ] Add team member to [TTS Slack](https://handbook.18f.gov/slack/#tts-staff)
- [ ] Add team member to #datagov-pmo (PMO only)
- [ ] Add team member to Data.gov slack channels
  - [ ] #bug-bounty
  - [ ] #bug-bounty-partners
  - [ ] #datagov-alerts
  - [ ] #datagov-ckan-multi
  - [ ] #datagov-comms
  - [ ] #datagov-devsecops
  - [ ] #datagov-notifications
  - [ ] #opp-data-analytics
- [ ] Add new team member to email lists
  - [ ] [Data.gov support list](https://groups.google.com/a/gsa.gov/forum/#!forum/datagov)
  - [ ] [Data.gov team list](https://groups.google.com/a/gsa.gov/forum/#!forum/datagovhelp)
- [ ] Make sure team member has 2FA enabled for their GitHub account and [request](https://github.com/GSA/GitHub-Administration/blob/master/README.md#requesting-access-to-the-gsa-organization) membership to GSA GitHub org
- [ ] Add team member to GitHub teams
  - [ ] [data-gov-admins](https://github.com/orgs/GSA/teams/data-gov-admin/members) (PMO only)
  - [ ] [data-gov-support](https://github.com/orgs/GSA/teams/data-gov-support/members) (non-PMO)
- [ ] Request TTS Bug Bounty access [#bug-bounty-partners](https://gsa-tts.slack.com/messages/C5JQCD9PH)
- [ ] Share Ansible vault keys with team member
- [ ] Add team member to monthly CKAN US working group calls
- [ ] Add team member to Uptrends via [email](https://docs.google.com/spreadsheets/d/1Z9Zpr1mpx-65i_fH2VTbVofPtidpLZs5cnkO0Jz53Vc/edit#gid=0)
- [ ] Add team member to [New Relic](https://newrelic.com)
- [ ] Add team member to [Docker Hub](https://cloud.docker.com/orgs/datagov/teams)
- [ ] Introduce team member at next TTS-Solutions meeting
- [ ] Introduce new team member to OMB team
- [ ] Introduce new team member to the Federal Geospatial Data Community
- [ ] Introduce new team member to government Open Data community at monthly meeting


### Tasks for new team member

- [ ] Ensure your GitHub account meets the criteria for [GSA GitHub org](https://github.com/GSA/GitHub-Administration/blob/master/README.md) (setup 2FA)
- [ ] Read through the [required reading list](https://github.com/GSA/datagov-deploy/wiki/Onboarding-Offboarding#reading-list)
- [ ] [Request access](https://docs.google.com/forms/d/e/1FAIpQLSetStmwqrbMWDz_WIlh1trjhP0PFCjKXHzshsJveYmtIvlG2Q/viewform) to Data.gov systems; select “Catalog Admin” for the system, and “Data.gov team member” for justification
- [ ] Add yourself for [AWS sandbox access](https://github.com/GSA/datagov-infrastructure-live/tree/master/iam#new-users)
- [ ] Add yourself for [jumpbox access](https://github.com/GSA/datagov-deploy/blob/develop/ansible/group_vars/all/vault.yml)
- [ ] Join the international [CKAN Government Working Group](https://docs.google.com/document/d/1d04ZmvSCjb3zhsIZW01wSkoRSzIiLyWen5Z8iwfzhIU/edit)
- [ ] Join [Open Data](https://digital.gov/communities/open-data/) community list
```


### Offboarding

[Create an issue for offboarding](https://github.com/GSA/datagov-deploy/issues/new?title=[Offboarding]+for+email-of-team-member) and paste in this content:

```
These tasks are performed by an Admin unless noted as an action for the outgoing team member.

- [ ] Team member should move all Data.gov related documents to team drives
- [ ] Team member should document any work in progress and schedule a hand-off for any remaining tasks
- [ ] Remove user from Data.gov GitHub teams
  - [ ] [data-gov-admins](https://github.com/orgs/GSA/teams/data-gov-admin/members)
  - [ ] [data-gov-support](https://github.com/orgs/GSA/teams/data-gov-support/members)
  - [ ] [data-gov-ckan-multi-partners](https://github.com/orgs/GSA/teams/data-gov-ckan-multi-partners)
- [ ] Remove access from [GSA GitHub org](https://github.com/GSA/GitHub-Administration/blob/master/README.md#removing-access-to-the-gsa-organization) (if leaving GSA)
- [ ] Remove team member from [AWS sandbox access](https://github.com/GSA/datagov-infrastructure-live/tree/master/iam#new-users)
- [ ] Remove team member from [jumpbox operators](https://github.com/GSA/datagov-deploy/blob/develop/ansible/group_vars/all/vault.yml)
- [ ] Remove team member from Data.gov email lists
  - [ ] [Data.gov support list](https://groups.google.com/a/gsa.gov/forum/#!forum/datagov)
  - [ ] [Data.gov team list](https://groups.google.com/a/gsa.gov/forum/#!forum/datagovhelp)
- [ ] Remove team member from Uptrends via [email](https://docs.google.com/spreadsheets/d/1Z9Zpr1mpx-65i_fH2VTbVofPtidpLZs5cnkO0Jz53Vc/edit#gid=0)
- [ ] Remove team member from [New Relic](https://newrelic.com)
- [ ] Remove team member from [Docker Hub](https://cloud.docker.com/orgs/datagov/teams)
- [ ] Remove team member from [Data.gov admin accesses](https://github.com/GSA/datagov-account-management) following procedure
```
