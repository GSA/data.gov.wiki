Data.gov's production DNS is hosted by GSA (*.data.gov). *.bsp.gsa.gov DNS requests should go to BSP as a generic ticket.

In order to make any updates, we must submit a Service Now ticket to the DNS team.

1. Open https://gsa.servicenowservices.com/sp/?id=sc_home
1. Search for "DNS"
1. Answer Yes for "Do you know the FISMA system?"
1. Select "Data.gov" for the "FISMA Group"

There is also a [GSA how-to for DNS requests](https://gsa.servicenowservices.com/sp/?id=kb_article&sys_id=075cd185db26578058c2fd721f96193b)

_Note: we would like to manage our own DNS in the future as there have been disadvantages to relying on a third-party team for any changes._

### Making changes to Netscaler

Note that when adding **new** domains to Netscaler, there is a catch-all rule `*.data.gov` that FCS should be aware of. New entries should have higher precedence than the *.data.gov rule, otherwise it will seem like the new domain hasn't been added.