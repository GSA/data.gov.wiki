|            |development-ssb|development-ssb-egress|management|management-egress|management-staging|management-staging-egress|prod|prod-egress|staging|staging-egress|development|development-egress|
|--------|---|---|---|---|---|---|---|---|---|---|---|---|
|catalog-web|                             |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|catalog-admin|                           |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|catalog-proxy|                           |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|catalog-fetch|                           |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|catalog-gather|                          |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|inventory|                               |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|inventory-proxy|                         |   |          |   |          |   |   | ✔️ |   | ✔️ |   | ✔️ |   |
|egress-proxy-gsa-datagov-prod|           |   |          |   |          |   |   |   |   | ✔️ |   |   |   |
|egress-catalog|                          |   |          |   |          |
|egress-catalog-web|                      |   |          |   |          |
|egress-catalog-admin|                    |   |          |   |          |
|egress-catalog-proxy|                    |   |          |   |          |
|egress-catalog-fetch|                    |   |          |   |          |
|egress-catalog-gather|                   |   |          |   |          |
|egress-inventory|                        |   |          |   |          |
|egress-dashboard|                        |   |          |   |          |
|egress|                                  |   |          |   |          |
|ssb-eks|                        1000(x1) |   | 1000(x1) |   | 1000(x1) |
|ssb-solrcloud|                  1000(x1) |   | 1000(x1) |   | 1000(x1) |
|ssb-smtp|                       256(x1)  |   | 256(x1)  |   | 256(x1)  |
|logstack-shipper|                        |   | 1000(x2) |   | 1000(x1) |
|egress-logstack-logstash|                |   |          |   | 64(x2)   |