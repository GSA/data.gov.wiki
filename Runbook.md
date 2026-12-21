# Runbook

This document describes common procedures for operation of Data.gov.

## Related procedures
- [[Keypair Rotation]]
- [[TLS SSL Certificates]]
- [[WAF and rate limiting]]
- [[Break Glass deployment]]
- [[Sync Production Data to Staging]]
- [[Nessus Agent Upgrade]]
- [[BSP or FCS requests]]

## Services
- [[catalog.data.gov]]
- [[inventory.data.gov]]
- [[www.data.gov]]
- [[Static sites]]
- [[harvest.data.gov]]

## Alerts

We designate two types of alerts:

- **Critical** -- drop what you are doing; an outage is happening or action is required to prevent one. Critical alerts go to #datagov-alerts.
- **Warning** -- indicates a problem but can wait until the next business day. Warnings go to #datagov-alerts as email notifications.

### New Relic: Host unavailable

Triggered when a host is not reporting to New Relic for 5 minutes.

#### Resolution
- [ ] Check [New Relic](https://infrastructure.newrelic.com/accounts/1601367/hosts/system) for obvious issues (high memory or CPU load)
- [ ] If the app is down, check cloud.gov for application status and recent deploy activity
- [ ] Restart the application via cloud.gov if needed
- [ ] If unresolvable, open a ticket with [[BSP or FCS requests|BSP-or-FCS-requests]]

### New Relic: High error rate

Triggered when 4xx or 5xx error rates exceed thresholds.

#### Resolution
- [ ] Check New Relic for which service is affected
- [ ] Review cloud.gov logs for the affected application
- [ ] Check recent deploys for a likely cause
- [ ] Escalate to the contractor team via #datagov-dev if not resolvable

### Troubleshooting Nessus scans

SecOps performs regular scans on our hosts. If the ISSO contacts us regarding IPs that could not be authenticated, see [[Nessus Agent Upgrade]] for current procedures.

---

> Note: This runbook is a stub and needs contractor input to document current alert resolution procedures for the cloud.gov-based stack.
