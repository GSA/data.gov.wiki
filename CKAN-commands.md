Documents common CKAN commands that are used for both [[inventory.data.gov]] and [[catalog.data.gov]].

## System administrator accounts

To create a system administrator account for CKAN, the user must first exist in the database by first logging into CKAN (through MAX.gov). Users must request access by following the [Account Procedures](https://github.com/GSA/datagov-account-management) first. This command should be run from one of the harvesters, e.g. catalog-harvester2p.

    $ sudo ckan sysadmin add <email-address>