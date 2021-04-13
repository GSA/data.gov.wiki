Requests to FCS/BSP are made through [Service Now](https://gsa.servicenowservices.com/sp/?id=sc_cat_item&sys_id=7a09e6672b523000a6e7a73319da1554) under a "Report Something Broken" or "Generic Request".

## Urgent requests

For urgent issues, like a production outage or a server being offline (even if backup is working), file an [Incident](https://gsa.servicenowservices.com/sp?id=get_help&sys_id=6a0129e16f08060092239d4eae3ee46c) (Report Something Broken). Include "Please route to GSA.FCS-Level-1" in the description. Include "Reboot ASAP" to void messaging back and forth for best time to reboot. If you don't get a quick response, email bsp-support@ with "[Urgent]" in the subject line and include the ticket number and description of the issue.

## Something not working

File an [Incident](https://gsa.servicenowservices.com/sp?id=get_help&sys_id=6a0129e16f08060092239d4eae3ee46c) (Report Something Broken). Include "Please route to GSA.FCS-Level-1" in the description.


## Infrastructure changes

Specify the Supervisor as any other Data.gov team member.

Fill out the short description.

> Please provision new instance catalog-web1p.prod-ocsit.bsp.gsa.gov

Include a simple note for justification.

> Needed for Data.gov

Add a comment with any additional details.

> We are adding an new instance for our catalog application. Please use he existing CloudFromation templates for catalog web instances.
> - name should be catalog-web1p.prod-ocsit.bsp.gsa.gov
> - SSH keypair should be the existing datagov-prod-v2 keypair.

Include a comment so it is routed to the correct team. For most requests:
> Please route to GSA.FCS-Level-1

For NetScaler changes:
> Please route to BSP CaaS and SAM Platform Support


