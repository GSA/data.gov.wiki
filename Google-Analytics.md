We use [Google Analytics](https://analytics.google.com/analytics/web/) for page view analytics. We send tracking data to three accounts.

Account Id | Name | Purpose
---------- | ---- | -------
UA-17367410-17 | REI | ??? Legacy? Can be removed?
UA-42145528-2 | Data.gov property | Main account for tracking data.gov sites.
UA-33523145-1 | [Digital Analytics Program (DAP)](https://digital.gov/guides/dap/) | Mostly for compliance, but helpful for tracking across all multiple gov sites. Feeds into [analytics.usa.gov](https://analytics.usa.gov/)

For CKAN, we use a custom extension, [GSA/ckanext-googleanalyticsbasic](https://github.com/GSA/ckanext-googleanalyticsbasic) which is a slimmed down implementation of [ckan/ckanext-googleanalytics](https://github.com/ckan/ckanext-googleanalytics) that supports multiple GA accounts.