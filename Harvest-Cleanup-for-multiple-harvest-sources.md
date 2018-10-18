###  CKAN to CKAN harvest locked
The DOI harvest source was locked up and could not be restarted or cleared. This was due to a number of harvest sources being created to access the same source, and causing packages (datasets) to be linked to both harvest sources. When trying to clear 1, the sql commands would fail on foreign keys still being linked. To allow for a clear and re-harvest, both sql commands have to be run simultaneously. To accomplish this, we used the sql commands here:

These commands are directly from the harvester clear commands, with the final delete statement removed and added as a final sql command. From this point, a formal clear of each harvest source should be run using the command line paster tool:

    `/usr/lib/ckan/bin/paster --plugin=ckanext-harvest harvester clearsource 34ce571b-cb98-4e0b-979f-30f9ecc452c5 -c /etc/ckan/production.ini`

    `/usr/lib/ckan/bin/paster --plugin=ckanext-harvest harvester clearsource 1f3ebea5-58d2-4aaa-85a0-e7ebda3074e7 -c /etc/ckan/production.ini`

If a harvest source exists but the package for the harvest source doesn't exist (the harvest source doesn't show up through the website and the above clear source fails), then it needs to be removed manually. To do this, use the scripts detailed here:

For DOI harvest clear on 10/18/2018, both of these steps were needed to be completed for a successful harvest to run.