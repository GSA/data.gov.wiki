This document describes common procedures for operation of Data.gov.

- [[Keypair Rotation]]
- [[TLS SSL Certificates]]
- [Escalation](#escalation)
- [catalog.data.gov](#catalogdatagov)
- [Alerts](#alerts)


## Escalation
_TODO is this different than the [Incident Response guide](https://docs.google.com/document/d/1NMs4I4eHyZsgArjjhaO4MHRzL3Mn4kK3rPAr4XMfyJ0/edit#heading=h.ko7cfiboeyti)?_

Whoever gets the alert would follow this process. You are now the Incident Commander.

- Alert received (via slack/email/twitter)
- "Acknowledge" the alert if available e.g. New Relic
- Drop an @here note on slack w/ alert content and context #datagov-devsecops channel: &quot;Looking into this&quot;. Use the Slack thread to communicate updates within the team.
- Request a pair for assistance. Others acknowledge, verify, and offer support in Slack thread.
- Open an Issue in [Data.gov Incident Response](https://github.com/gsa/datagov-incident-response/issues/new/choose) with link to alert. This is to document the Incident.
- Assign and delegate tasks to person(s) most capable to solve issue with @user
  - If **site is down** email Data.gov PMO (datagov@gsa.gov; john.jediny@gsa.gov, hyon.kim@gsa.gov) and all support team members:
      - If there is no response from team members via slack/email within 15 minutes, call/text cell phones.
      - Team member phone numbers can be found in their slack profiles and in the [TTS Team Contact Sheet](https://docs.google.com/spreadsheets/d/1QqqS_-V44MHyVqRIyHj6Eojg1Oz5EC3fS3j1e3mDrkg/edit#gid=3).
- Get written confirmation as a comment that assigned member is handling the issue and they have needed support to resolve.
  - If after hours or during weekend, the assigned person should be phoned to have this immediately brought to their attention if there is no response on the issue in 10 minutes. This step is not complete until there is written confirmation that work is underway.
- All project team members are responsible for monitoring progress and providing updates/context to github issue with more information as it is received.

Note: If at all possible, there should be two sets of eyes to review the code on any emergency changes pushed straight to production.

**Once Resolved:**

- Ensure that issue is fully up to date with all information learned about the problem

- Schedule retroactive meeting to review response (and update this document with lessons learned) and conduct root cause analysis.
  - write up additional github issue and submit PR if it was preventable via code
  - prioritize and resolve github issues

## catalog.data.gov

This describes the service running at [catalog.data.gov](https://catalog.data.gov/).


### Harvest source stats

[ckan-php-manager](https://github.com/GSA/ckan-php-manager) performs several tasks, including generating a report on harvest sources. See README for full instructions.

    $ php cli/harvest_stats_csv.php


Columns include:

- title
- name
- url
- created
- source_type
- org title
- org name
- last_job_started
- last_job_finished
- total_datasets


### Alert conditions

Common alerts we see for catalog.data.gov.


#### Rapid consumption of memory

Usually manifesting as a New Relic Host Unavailable alarm, the apache2 services (CKAN) consume more and more memory in a short amount of time until they eventually lock up and become unresponsive. This condition seems to affect multiple hosts at the same time.


##### Resolution

- [ ] From the jumpbox, reload apache2 using Ansible across the web hosts

      $ ansible -m service -a 'name=apache2 state=reloaded' -f 1 catalog-web-v1

- [ ] For any individual failed hosts, use `retry_ssh.sh` to repeatedly retry the apache2 restart on the host. Run this in a tmux session to prevent disconnects.

      $ ./retry_ssh.sh $host sudo service apache2 restart

- [ ] Because the OOM killer might have killed some services in order to recover, reboot hosts as necessary.

      $ ansible-playbook actions/reboot.yml --limit catalog-web-v1 -e '{"force_reboot": true}'


## Alerts

This section covers procedures for common alerts and events.

We designate two types of alerts, "Critical" and "Warning".

Critical alerts are the kind of stuff that you should drop what you're doing to address because it means that an outage is happening or an action is required to prevent an outage. Critical alerts should go to #datagov-alerts as well as email.

Warnings are things that indicate a problem, but they can wait until Monday morning to be addressed. We usually send warnings as email notifications to datagovhelp@.


### New Relic Incident OPENED:'Host unavailable (production)'

This is a generic alarm that is triggered when a host is not reporting to New Relic for 5 minutes. It can indicate all kinds of issues where the system is not responsive.


#### Resolution

- [ ] Check the host in [New Relic](https://infrastructure.newrelic.com/accounts/1601367/hosts/system) for obvious issues (high memory or CPU load).
- [ ] SSH into the host, verify that newrelic-infra is running.

      $ sudo service newrelic-infra status

- [ ] See role-specific runbooks for more information.
- [ ] Reboot the host if you still cannot resolve.
- [ ] If you cannot SSH into the host, open a ticket with [[FCS | BSP-Requests]].


### Generic "catalog.gsa.gov" is down error from Uptrends

#### Resolution

- [ ] Investigate CKAN error logs on catalog-web hosts
  `dsh -g catalog-web -c -M sudo tail -f /var/log/apache2/ckan.error.log`

If it appears to be a solr issue, restart the solr service.

```
ssh to jump
cd datagov-deploy/ansible
pipenv shell
ansible solr -m service -a "name=solr state=restarted" -f 1
ansible catalog-web -m service -a "name=apache2 state=restarted" -f 1
ansible inventory-web -m service -a "name=apache2 state=restarted" -f 1
```


### "awscloudfront-AWS-CloudFront-High-5xx-Error-Rate" and "awscloudfront-AWS-CloudFront-High-4xx-Error-Rate" email notifications

These alerts come from our CloudFront AWS account (this is separate from BSP or sandbox). These notifications are only setup for catalog on production. They indicate that catalog-web is having an issue.

#### Resolution

- [ ] Investigate CKAN error logs on catalog-web hosts
  `dsh -g catalog-web -c -M sudo tail -f /var/log/apache2/ckan.error.log`

_Note: as of March 2019, the GSA DNS system is having intermittent timeouts that result in 5xx alarm from CloudFront. You can correlate this against Uptrends alerts, which would appear as a DNS Lookup Error._


### Status Check Alarm: "DATAGOV-Production-DatagovSolr1StatusCheckAlarm"

These notifications signal that one of the solr hosts is not responding properly. Identify which host it is and reboot the host. Usually there is a New Relic "Host unavailable" alert that goes with it.


#### Resolution

- [ ] Identify the solr host and reboot
  `ansible-playbook actions/reboot.yml --limit $solr_host`

### "Host needs a reboot" email notification from unattended-upgrades/reboot-notifier

unattended-upgrades is an apt package that installs the latest OS packages and security updates. Usually packages are updated and services are restarted without any additional action. If this notification is received, a reboot is required to complete the upgrade. reboot-notifier will also send out a notification if a reboot is required for some other reason.

- [ ] `ansible-playbook actions/reboot.yml --limit $host`

_Note: jumpboxes are not included in the reboot playbook and should be rebooted manually:_

- [ ] `sudo reboot`
- [ ] wait for jumpbox to restart and ensure connectivity.

If any host does not come back up, [[open a ticket with BSP|BSP-requests]].


### Broken links detected email notification

Broken links were detected on pages within WordPress. The WP content manager is responsible for following up on these notifications.


### AWS CloudWatch Alarm email notification

These emails have different subject lines e.g "ALARM: "DATAGOV-Production-CatalogPostgresRDSDBInstanceReplica2CPUAlarm..." in US East (N. Virginia)".

The alarms are configured in the BSP environment and therefore need to be edited by creating BSP tickets. The resolution is specific to the alarm.


### Troubleshooting Nessus scans

SecOps performs regular scans on our hosts. Occasionally, there is an issue with the nessus agent and the ISSO might contact us regarding specific IPs that could not be authenticated.

- [ ] Lookup the host IP address in our [System Inventory](https://docs.google.com/spreadsheets/d/1ZYahWuDasufr8VXCHJSlrXHB6-UYk7g2agU87MMKnCk/edit#gid=1724757408) to confirm it is still a valid host
- [ ] Connect to the host and run `sudo /opt/nessus_agent/sbin/nessuscli agent status`

You should see that it is linked to a Helix endpoint and no errors.

If you need to re-link the nessus agent, run common playbook.

- [ ] `ansible-playbook common.yml --tags nessus --limit $host`