The login.gov SAML certificate needs to rotated every year by updating the IdP metadata endpoints. It happens in the spring time. Once we are notified, or it is announced at https://developers.login.gov/saml/getting-started/#annual-certificate-rotation, we have one month's time to get it done. We will need to update the IdP metadata for all applications that use the login.gov as IdP, including its sandbox (https://idp.int.identitysandbox.gov/) and production (https://secure.login.gov/) environments. At the same time, optionally, we will do the annual SP certificate renewals for applications in production environment.

# Process overview
1. IdP metadata update is done in application code. Get the latest metadata and update the offline copy of the IdP XML and have the code deployed. No change needed on login.gov dashboard.
2. [Optional] Generate a new SP certificate from the command line. Upload the public certificate to the login.gov dashboard, then base64-encode the private key and update the cloud.gov CF environment variables. Following that order should avoid login downtime. For apps on the [login.gov sandbox dashboard](https://dashboard.int.identitysandbox.gov/service_providers), we can make the updates ourselves. For apps in [login.gov production dashboard](https://portal.login.gov/service_providers), we make the update then need to submit a change request to deploy.

# Steps to update IdP and SP certificates in different environments:

## Update IdP metadata:
Download lastest IdP metadata, for example, for the year of 2021 metadata rotation, the endpoints are https://idp.int.identitysandbox.gov/api/saml/metadata2021 for login.gov sandbox IdP, or https://secure.login.gov/api/saml/metadata2021 for login proudction IdP. Replace the IdP metadata XML for each app at:

- **Catalog (local docker)** uses `ckan/saml2/idp.xml`
- **Catalog (developmenet)** uses `ckan/setup/login.sandbox.idp.xml`
- **Catalog (staging)** uses `ckan/setup/login.production.idp.xml`
- **Catalog** uses `ckan/setup/login.production.idp.xml`

- **Inventory (developmenet)** uses `config/login.sandbox.idp.xml`
- **Inventory (staging)** uses `config/login.production.idp.xml`
- **Inventory** uses `config/login.production.idp.xml`


## Renew CKAN app SP certificates [Optional]:
### Renew CKAN app SP certificates for 1 year:
Run command
```
$ openssl req -x509 -nodes -newkey rsa:4096 -keyout mykey.pem -out mycert.pem -days 395 -config <(
cat <<EOF
[req]
prompt = no
default_md = sha256
distinguished_name = dn

[ dn ]
C=US
ST=District of Columbia
L=Washington
O=General Services Administration
OU=Technology Transformation Service
emailAddress=datagovhelp@gsa.gov
CN=[domain-name-for-service-provider]

EOF
)
```
Note: we use 395 days to give ourselves an extra 30-day grace period before the certificate expires.

Replace the CN value `[domain-name-for-service-provider]` with the corresponding domain names of the apps, so that the certificates are recognizable. This command will generate two files: `mykey.pem` as the private key and `mycert.pem` as the public certificate.

### Update SP public certificate on the login.gov dashboard
We have three **Active** apps and four **Inactive** apps on sandbox login.gov dashboard:

* [Catalog (local docker)](https://dashboard.int.identitysandbox.gov/service_providers/1297) on sandbox
* [Catalog (development)](https://dashboard.int.identitysandbox.gov/service_providers/1405) on sandbox
* [Catalog (staging)](https://dashboard.int.identitysandbox.gov/service_providers/1412) on prod
* [Catalog](https://dashboard.int.identitysandbox.gov/service_providers/1413) on prod
* [Inventory (development)](https://dashboard.int.identitysandbox.gov/service_providers/1381) on sandbox
* [Inventory (staging)](https://dashboard.int.identitysandbox.gov/service_providers/1354) on prod
* [Inventory](https://dashboard.int.identitysandbox.gov/service_providers/1355) on prod

For each app, upload `mycert.pem` so the app has the new public certificate. You may see multiple certificates, some of which expired years ago. It is OK to leave them in place for now. We can clean them up in a later step.

For apps hosted on login.gov sandbox, changes take effect immediately. For apps on login.gov prod, after the change, you need to follow the link provided in the app to submit a change request to have it deployed by login.gov support team. In the change request form, choose `General Services Administration` as the Agency and use the following Application names. The `FCS` names are legacy values, but they must match the names in the Signed Interagency Agreement (IAA).
- `Catalog@FCS (staging)`
- `Data.gov Catalog`
- `Inventory@FCS (staging)`
- `Data.gov Inventory`


### Update SP certificates for cloud.gov apps:

#### public certificate update
In the code, replace the [placeholder text](https://github.com/GSA/catalog.data.gov/blob/beb6eaf8d7490b675a77a6ea1812cd2ee5902eff/vars.prod.yml#L24-L27) with the public certificates.

#### private key update

Run cf command `cf env catalog-admin` to get the credential value for service `catalog-secrets`. It is `cf env inventory` for `inventory-secrets`. For example
```
{
  "CKAN___BEAKER__SESSION__SECRET": "[...]",
  ...
  "SAML2_PRIVATE_KEY": "LS0..."
}
```
Save it as file `secrets.json` in your local.

Run shell command `openssl base64 -in mykey.pem -A -out key-encoded.txt` to encode the private key into an unwrapped string. Use the content of file `key-encoded.txt` to replace the value for `SAML2_PRIVATE_KEY` in file `secrets.json`.

Run cf command `cf uups catalog-secrets -p secrets.json` to update the cf service `catalog-secrets`. Restart the catalog-admin app to pick up the updated `SAML2_PRIVATE_KEY` value.

These steps need to be done 6 times to complete private key update for all apps `Catalog` and `Inventory` in cf spaces `development`, `staging` and `prod`.

Do this step after you update the active apps in the sandbox, or after the login.gov team confirms that our change requests have been completed. Otherwise SAML login will break.

Confirm that SAML login is working for the apps with the new certificates. At that point, you can return to the login.gov sandbox portal and delete all other older certificates. This step is optional.

### To update SP certificates for local docker Catalog app:
SP certificates go to `ckan/saml2/pki/mycert.pem` and `ckan/saml2/pki/mykey.pem`.

### Save SP certificates to the team Google Drive
Location: [DatagovDevSecOps > secrets](https://drive.google.com/drive/u/1/folders/1VguFPRiRb1Ljnm_6UShryHWDofX0xBnU). The files are version-controlled, so upload the certificate files as a new version. Do this before the next step so other team members have access to the certificates they need.


# Other thoughts
1. login.gov works with self-signed and expired SP certificates. That is why the SP certificate annual rotation is optional. It is NOT a login.gov SAML integration requirement.
2. With signed SAML requests, we can keep multiple certificates on the dashboard and let the login.gov server pick the correct one to respond with. That is why it is OK to leave older certificates on the server. But it a good practice to delete old, not-in-use, certificates during the update.
3. For local docker and development SP certificates, it is OK to give it a longer expiry date, say 10 years.
4. Production CKAN applications should NOT use login.gov sandbox environment. Sandbox has no ATO, is not cleared for official use.
