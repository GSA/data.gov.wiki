What's blocking SOLR 8 release?
- AMI's applied and tested (https://github.com/GSA/data.gov/issues/3808)
- Kubernetes static deployment "prod named" up and stable (https://github.com/GSA/data.gov/issues/3807)
	- State stored in s3
	- New cluster defined
	- Documentation on management
	- cluster available to SOLR broker
	- ? Implement CI/CD (or at least plan on PR)
- Resolution on SOLR harvesting issues (catalog specific) https://github.com/GSA/data.gov/issues/3797
- SSP updates and/or Ryan approval (off-board)