Requests to BSP are made through [Service Now](https://gsa.servicenowservices.com/sp/?id=sc_cat_item&sys_id=7a09e6672b523000a6e7a73319da1554) under a "Generic Request".

Specify the Supervisor as any other Data.gov team member.

Fill out the short description.

> Please force reboot catalog-web1p.prod-ocsit.bsp.gsa.gov

Include a simple note for justification.

> Needed for Data.gov

Add a comment with any additional details.

> catalog-web1p.prod-ocsit.bsp.gsa.gov is unresponsive over SSH, please force reboot.

Include a comment so it is routed to the correct team. For most requests:
> Please route to GSA.FCS-Level-1

For NetScaler changes:
> Please route to BSP CaaS and SAM Platform Support


## Urgent requests

For urgent issues, like a production outage or a server being offline (even if backup is working), file an [Incident](https://gsa.servicenowservices.com/sp?id=get_help&sys_id=6a0129e16f08060092239d4eae3ee46c) (Report Something Broken) instead. Include "Please route to GSA.FCS-Level-1" in the description. Include "Reboot ASAP" to void messaging back and forth for best time to reboot. If you don't get a quick response, email bsp-support@ with "[Urgent]" in the subject line and include the ticket number and description of the issue.

## Certificate Changes

For any certificate changes, you will need to involve the GSA SecOps team. Add a note saying `FCS, please reach out to the GSA SecOps team to coordinate timing`. Should also raise for awareness on the FCS Google Chat, that `Team, ticket number __ is a certificate change and will require coordination with GSA SecOps. Please let us know the timing that is decided upon so that we can be ready to assist if necessary.`