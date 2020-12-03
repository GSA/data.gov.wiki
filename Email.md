Data.gov uses smtp.gsa.gov to send all email within the BSP environment. [BOD 18-01](https://cyber.dhs.gov/bod/18-01/) governs some of our configuration. This includes SPF and DMARC.

_Note: In October 2020, our sending address was [changed](https://github.com/GSA/datagov-deploy/issues/507#issuecomment-716686962) to data.gsa.gov for compatibility with GSA's SMTP servers. Eventually, we'd like to be using [data.gov again](https://github.com/GSA/datagov-deploy/issues/2321)._


## Sender Policy Framework (SPF)

SPF must be configured as per BOD 18-01. It authorizes smtp.gsa.gov (and its SPF record) as authorized senders for the Data.gov domain. That means that **any email we send must use the From address of @data.gsa.gov**. Mail From localhost or the BSP hostname will be rejected. We have some sender rewrite rules in the postfix config to rewrite sender addresses to @data.gsa.gov in most cases.

```
dig +noall +answer TXT data.gsa.gov | grep v=spf1
data.gsa.gov.           1800    IN      TXT     "v=spf1 ip4:34.193.244.109 include:gsa.gov ~all"
```

To update the record, you must open a [[DNS]] ticket with GSA.


## Domain-based Message Authentication, Reporting & Conformance (DMARC)

DMARC must be set as per BOD 18-01. It requires a policy of "reject" if an email fails.

```
$ dig +noall +answer TXT _dmarc.data.gsa.gov
_dmarc.data.gsa.gov.    1800    IN      TXT     "v=DMARC1; p=reject; fo=1; pct=100; ri=86400; rua=mailto:gsalogin@rua.agari.com,mailto:dmarcreports@gsa.gov,mailto:reports@dmarc.cyber.dhs.gov; ruf=mailto:gsalogin@ruf.agari.com,mailto:dmarcfailures@gsa.gov"
```

To update the record, you must open a [[DNS]] ticket with GSA.


### Agari

We use [Agari](https://gsa-tts.bp.agari.com/) provided through TTS which processes DMARC aggregate and forensic report analysis and alerting. See (see [#admins-dmarc](https://gsa-tts.slack.com/archives/CNDTG5ML5)) or @adborden for access.


## DomainKeys Identified Mail (DKIM)

DKIM is not implemented.

_Note: since GSA also does not implement DKIM, I suspect smtp.gsa.gov would not be able to support DKIM for data.gov._
