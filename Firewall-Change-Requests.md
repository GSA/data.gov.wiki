For all apps, there is usually an ingress and an egress. See each repo for what ingress
systems may be in place, but all apps should use the https://github.com/GSA/cg-egress-proxy
for egress...

## _Deprecated content, no longer relevant_
Refer to our [firewall rules request form](https://docs.google.com/spreadsheets/d/1-fYQmlY4M3_VBA2GF4aXKmVd7y0Y1TcmVBR5zMjxD4E/edit?ts=5cacc278#gid=1191460452) for an overview. Knowing the existing [Data.gov subnets](https://docs.google.com/document/d/19PwTE6rFay5fghAYcNjKCkeLM4OfZG7TqZ4lAL9hZpA/edit#heading=h.4v7vqz83ceoj) can be useful.

1. Go to https://servicedesk.gsa.gov
1. Go to `Order Something`
1. Select `Firewall Change Request` (FCR)
1. For System POC, choose Hyon
1. For Service/Staff Office, choose "Federal Acquisition Services"
1. For Fisma System, choose "FAS Cloud Service (FCS)". ISSO and ISSM should auto populate.
1. Fill out the details and click "Add"

## Firewall Change Request (FCR) Form
The FCR has approval workflows built in, which include a `supervisor` as well as `ISSO` contact that will need to approve the ticket.

In the "additional comments" section, add a note that these are Trend Micro rules which requires some special handling on the SecOps side.


## Understanding Firewall Tiers
As for APP --> APP and WEB --> APP, that's terminology used to represent the tiers.  Usually (there are rare exceptions) that there are 3 tiers, which are WEB, APP, and DB.  They flow of access is usually (again there are rare exceptions) from WEB --> APP --> DB as well as laterally from WEB --> WEB, APP--> APP, and DB --> DB.  So, essentially, WEB can make a connection to WEB or APP, APP can make a connection to APP or DB, and DB can only make a connection to DB.  WEB typically doesn't talk directly to DB (has to go to APP first) and traffic can't flow backward (i.e. APP cannot make a connection to WEB nor can DB make a connection to APP or WEB).

## Example
tcp/8983 is not part of the WEB -> APP rules, the FCR would look like:
```
SOURCE: 10.xxx.x.xxx, 10.xxx.x.xxx, 10.xxx.x.xx
DESTINATION: 10.xxx.x.xxx
SERVICE: tcp/8983
```