We use MAX.gov for authenticating agency staff on most of our data.gov applications.

## SAML2 SSO primer

Here's a quick overview of how SAML2 single sign-on works. You might want to get into more detail [here](https://www.componentspace.com/documentation/samlv20-core/ComponentSpace%20SAML%20v2.0%20Primer.pdf). If you need to debug one of the SAML2 libraries, you'll probably want to dig deeper into the [SAML2 spec](https://www.oasis-open.org/standards#samlv2.0).

Data.gov acts as a Service Provider (SP) and MAX.gov is the Identity Provider (IdP).

SPs and IdPs need to know some basic information about each other which is provided in the form of XML metadata. This designates which endpoints to use and how to communicate with those endpoints (e.g. POST vs redirect).

When the SP needs to authenticate a user (subject), it makes an AuthnRequest to the IdP, requesting specific attributes about the subject. The process is asynchronous, so when the SP initiates the request, it records some information about it's request, and then when it receives the SAML response, it can record the session as authenticated.

## Working with MAX.gov

We provide metadata for our applications on this [MAX.gov community page](https://community.max.gov/pages/viewpage.action?pageId=1109066197). The metadata files are provided as attachments on the community page.

When updating a metadata attachment, please provide it as a new version to the existing metadata file. In the past, we've grouped hosts together per environment in a single file. When providing new/updated metadata, please separate it out into its own file, one per host.

Instance    | Application | Host | Metadata attachment
----------- | ----------- | ---- | -------------------
production  | wordpress   | [www.data.gov](https://www.data.gov/) | [production.wordpress.xml](https://community.max.gov/download/attachments/1109066197/production.wordpress.xml?api=v2)
production  | *           | *    | [production.consolidated.xml](https://community.max.gov/download/attachments/1109066197/production.consolidated.xml?api=v2)
staging     | crm         | [crm-datagov.dev-ocsit.bsp.gsa.gov](https://crm-datagov.dev-ocsit.bsp.gsa.gov/) | [staging.crm.xml](https://community.max.gov/download/attachments/1109066197/staging.crm.xml?api=v2)
staging     | dashboard   | [dashboard-datagov.dev-ocsit.bsp.gsa.gov](https://dashboard-datagov.dev-ocsit.bsp.gsa.gov/) | [staging.dashboard.xml](https://community.max.gov/download/attachments/1109066197/staging.dashboard.xml?api=v2)
staging     | *           | *    | [staging.consolidated.xml](https://community.max.gov/download/attachments/1109066197/staging.consolidated.xml?api=v2)
local       | wordpress   | [datagov.localserver](http://datagov.localserver/) | [local.wordpress.xml](https://community.max.gov/download/attachments/1109066197/local.wordpress.xml?api=v2)
local       | catalog     | [localhost:8080](http://localhost:8080) | [local.catalog.xml](https://community.max.gov/download/attachments/1109066197/local.catalog.xml?api=v2)

## CKAN applications

For catalog and inventory, SAML2 authentication is provided by [ckanext-saml2](https://github.com/GSA/ckanext-saml2). There are a handful of places that need to be configured.

- sp_config.py in ckanext-saml2 provides the SP configuration passed directly to [pysaml2](https://github.com/IdentityPython/pysaml2). This co
- attributemaps provide a mapping


## SimpleSAML PHP applications

This includes dashboard and crm apps.

[simplesamlphp.org](https://simplesamlphp.org/docs/stable/simplesamlphp-install) describes how to install and configure simplesaml.

If you upgrade simplesaml, you may have to submit an updated SP metadata file to MAX.gov. We've had to do this in the past when upgrading from 1.14.x to 1.16.x.

Configuration is in code in datagov-deploy, but you can log into the [SimpleSAML admin](https://crm-datagov.dev-ocsit.bsp.gsa.gov/simplesaml/index.php) to review.

Once configured and the application is running, you can fetch the SP metadata directly from the application.

    $ curl 'https://dashboard-datagov.dev-ocsit.bsp.gsa.gov/simplesaml/module.php/saml/sp/metadata.php/max?output=xhtml' > sp.xml

`sp.xml` should be submitted to MAX.gov.
