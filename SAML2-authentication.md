We use MAX.gov for authenticating agency staff on most of our data.gov applications and migrating to Login.gov.

## SAML2 SSO primer

Here's a quick overview of how SAML2 single sign-on works. You might want to get into more detail [here](https://www.componentspace.com/documentation/samlv20-core/ComponentSpace%20SAML%20v2.0%20Primer.pdf). If you need to debug one of the SAML2 libraries, you'll probably want to dig deeper into the [SAML2 spec](https://www.oasis-open.org/standards#samlv2.0).

Data.gov acts as a Service Provider (SP) and MAX.gov/Login.gov is the Identity Provider (IdP).

SPs and IdPs need to know some basic information about each other which is provided in the form of XML metadata. This designates which endpoints to use and how to communicate with those endpoints (e.g. POST vs redirect).

When the SP needs to authenticate a user (subject), it makes an AuthnRequest to the IdP and requests specific attributes about the subject. The process is asynchronous, so when the SP initiates the request, it records some information about its request, and then when it receives the SAML response, it can record the session as authenticated.


## Working with MAX.gov

We provide metadata for our applications on this [MAX.gov community page](https://community.max.gov/pages/viewpage.action?pageId=1109066197). The metadata files are provided as attachments on the community page.

When updating a metadata attachment, please provide it as a new version to the existing metadata file. MAX has asked us to group applications together per environment as a single consolidated file.

Instance    | Application | Host | Metadata attachment
----------- | ----------- | ---- | -------------------
production  | *           | *    | [production.consolidated.xml](https://community.max.gov/download/attachments/1109066197/production.consolidated.xml?api=v2)
staging     | *           | *    | [staging.consolidated.xml](https://community.max.gov/download/attachments/1109066197/staging.consolidated.xml?api=v2)


## Working with Login.gov

- [Developer Documentation](https://developers.login.gov/)
- [Sandbox Dashboard](https://dashboard.int.identitysandbox.gov/)

Login.gov has a self-service [application dashboard](https://dashboard.int.identitysandbox.gov/) where you can configure your SAML2 sandbox applications. Login.gov also supports OpenID Connect, but we are currently only using SAML2 authentication.

Before applications move from the sandbox to production, Assertion Encryption must be enabled. Contact the Login.gov team to promote your sandbox application to production.

Login.gov rotates their credentials every year in March. They usually send out notifications when it is time to update our config. For all of our SAML2 applications:

- Update the IdP metadata
- Update the IdP certificate (if applicable)
- Rotate our SP certificate/key

Here listed [login.gov SAML certificate rotation steps](https://github.com/GSA/datagov-deploy/wiki/Login.gov-SAML-certificate-rotation-steps).

## CKAN applications

For catalog and inventory, SAML2 authentication is provided by [ckanext-saml2](https://github.com/GSA/ckanext-saml2). There are a handful of places that need to be configured.

- sp_config.py in ckanext-saml2 provides the SP configuration passed directly to [pysaml2](https://github.com/IdentityPython/pysaml2). This co
- attributemaps provide a mapping


## SimpleSAML PHP applications

This includes wordpress, dashboard, and crm apps.

[simplesamlphp.org](https://simplesamlphp.org/docs/stable/simplesamlphp-install) describes how to install and configure simplesaml.

If you upgrade simplesaml, you may have to submit an updated SP metadata file to MAX.gov. We've had to do this in the past when upgrading from 1.14.x to 1.16.x.

Configuration is in code in datagov-deploy, but you can log into the [SimpleSAML admin](https://crm-datagov.dev-ocsit.bsp.gsa.gov/simplesaml/index.php) to review. The admin login is disabled by default via [nginx](https://github.com/GSA/datagov-deploy/blob/e7a74f7fc1a137988d3a69553ae89bd45c5167ff/ansible/roles/software/crm/crm-sudo-2-init/templates/crm.nginx.conf#L85-L89), so you must first comment out a few lines to enable it. The password will be in the ansible vault, or the saml config file on the application hosts.

Once configured and the application is running, you can fetch the SP metadata directly from the application.

    $ curl 'https://dashboard-datagov.dev-ocsit.bsp.gsa.gov/simplesaml/module.php/saml/sp/metadata.php/max?output=xhtml' > sp.xml

`sp.xml` should be submitted to MAX.gov.


## Certificates

In most cases, it is okay to use a self-signed certificate for the Service Provider since certificates are shared out-of-band through metadata.

Generate a new certificate and key with a 2-year expiration.

    $ openssl req -newkey rsa:4096 -nodes -keyout key.pem -x509 -days 730 -out certificate.pem

The attributes of the certificate are not critical, but helpful to tell certificates apart.
```
Country Name (2 letter code) []:US
State or Province Name (full name) []:DC
Locality Name (eg, city) []:Washington
Organization Name (eg, company) []:GSA
Organizational Unit Name (eg, section) []:TTS
Common Name (eg, fully qualified host name) []:Data.gov (development)
Email Address []:datagovhelp@gsa.gov
```