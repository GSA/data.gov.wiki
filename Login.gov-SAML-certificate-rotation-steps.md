The login.gov SAML certificate needs to rotated every year by updating the IdP metadata endpoints. It happens in the spring time. Once we are notified, or it is announced at https://developers.login.gov/saml/#annual-certificate-rotation, we have one month's time to get it done. We will need to update the IdP metadata for all applications that use the login.gov as IdP, and at the same time renew SP certificates for applications in production environment. For non-production applications, SP certificated expiry dates need to be checked ([here](https://dashboard.int.identitysandbox.gov/service_providers)) and we need to make sure they have at least two years life so that they won't stop working before the next spring.

# Process overview
1. IdP metadata update is done in application code. Update the endpoint url or offline copy of the IdP XML and have the code deployed. No change needed on login.gov dashboard.
2. New SP certificate is generated via command line. Its public certificate and private key are then added to application code to get deployed. Public certificate also needs to be updated on login.gov dashboard. Code deployment and public certificate update should be synchronized to minimize downtime. For apps on [login.gov sandbox dashboard](https://dashboard.int.identitysandbox.gov/service_providers), we can update them ourselves. For apps on login.gov production, we need to update a mirror copy of production app on sandbox dashboard, verify the change works, then submit a [change request](https://developers.login.gov/production/#changes-to-production-applications) to login.gov support. The request needs to be submitted at least one week prior to scheduled deployment date. Login.gov deployment schedule is [weekly on Thursday](https://developers.login.gov/production/#deployments).

# Steps to update IdP and SP certificates in different environments:

## FCS apps (currently production)
### To update IdP metadata endpoint:
Search `saml2_idp_metadata_url` in `mgmt`, `production`, `staging` Ansible group vars and replace them with new endpoint. Other login.gov saml urls (`jenkins_saml_idp_logout_url`, `saml2_idp_url`) should be updated at the same time. For example, for [spring 2021 rotation](https://github.com/GSA/datagov-deploy/issues/3004) , we changed metadata url of login.gov sandbox apps from `https://idp.int.identitysandbox.gov/api/saml/metadata2020` to `https://idp.int.identitysandbox.gov/api/saml/metadata2021`.

### To renew CKAN app SP certificates for 2 years (730 day):
Run command
```
$ openssl req -x509 -nodes -newkey rsa:4096 -keyout mykey.pem -out mycert.pem -days 730 -config <(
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
Replace the CN value `[domain-name-for-service-provider]` with the correct domain name. Use the generated `mykey.pem` for private_key value and `mycert.pem` for public_certificate value to assign to Ansible variables: 
`vault_inventory_next_saml2_sp_public_certificate`,
`vault_inventory_next_saml2_sp_private_key`,
`catalog_next_saml2_sp_public_certificate`,
`vault_catalog_next_saml2_sp_private_key`.

### To renew Jenkins CI SP certificates for 2 years (730 days): 
Details in [datagov-deploy-jenkins saml readme doc](https://github.com/GSA/datagov-deploy-jenkins/blob/master/docs/saml.md). Here are the specific steps:
1. Renew the Jenkins SAML keystore file specified as `jenkins_saml_keystore_path` in [management group vars](https://github.com/GSA/datagov-deploy/blob/master/ansible/inventories/mgmt/group_vars/all/vars.yml) for 2 years (730 days):
```
$ docker pull jenkins
$ docker run --rm -it -v $(pwd):/app -w /app jenkins bash -c "\$JAVA_HOME/bin/keytool -genkeypair -alias saml-key -keypass $privatekeypass -keystore saml-key.jks -storepass $keystorepass -keyalg RSA -keysize 4096 -validity 730"
```
Values of `$keystorepass` and `$privatekeypass` used in this command can be found as `vault_jenkins_saml_keystore_password` and `vault_jenkins_saml_private_key_password` in the [management vaulted vars](https://github.com/GSA/datagov-deploy/blob/master/ansible/inventories/mgmt/group_vars/all/vault.yml) file. Use the original value in the comments, not the Jenkins encrypted ones. Java `keytool` asks for `Name` instead of `emailAddress` as in `openssl` command. Use `Data.gov` for the `Name`.

2. Run this command to show the generated public certificate value:
```
$ docker run --rm -it -v $(pwd):/app -w /app jenkins bash -c "\$JAVA_HOME/bin/keytool -list -rfc -keystore saml-key.jks -alias saml-key -storepass $keystorepass"
```
3. Use `ansible-vault` to encrypt the generated `saml-key.jks` file:
```
$ pipenv run ansible-vault encrypt --encrypt-vault-id=production path/to/saml-key.jks
```
Please make sure in your .env file the `ANSIBLE_VAULT_IDENTITY_LIST` is formatted as `vault-id@latest-production-secret`, such as 
```
ANSIBLE_VAULT_IDENTITY_LIST=[...]sandbox@/path/to/sandbox-v20201201.txt,production@/path/to/production-v20201201.txt[...]
```
Update the new CKAN SP certificates and Jenkins SP certificate on login.gov sandbox dashboard, then submit a change request to login.gov to get deployed to production, as described in the Process overview section.

## Sandbox apps
We have same set of CKAN and Jenkins CI service provider apps in AWS sandbox environment. Using same process as FCS SPs, we will have IdP metadata endpoint updated every year, SP certificates updated if they are expiring in less than two years. 10 years (3650 days) expiry date can be used when generating new SP certificates. Update SP certificate at [login.gov sandbox dashboard](https://dashboard.int.identitysandbox.gov/service_providers).

## Catalog local Docker apps
Download the latest IdP metadata, for example, https://idp.int.identitysandbox.gov/api/saml/metadata2021. Use the content to replace [Docker idp.xml](https://github.com/GSA/catalog.data.gov/blob/main/ckan/saml2/idp.xml). SP certificates (`ckan/saml2/pki/mycert.pem` and `ckan/saml2/pki/mykey.pem`) should be updated if they are expiring in less than two years. 10 years (3650 days) expiry date can be used when generating new SP certificates. Update SP certificate at [login.gov sandbox dashboard](https://dashboard.int.identitysandbox.gov/service_providers).

## Molecule
Simply update the links of `saml2_idp_metadata_url` and `saml2_idp_url` for the new year in file `molecule.yml`. The `saml2_sp_public_certificate` can be left as expired. 

## cloud.gov apps
### To update IdP metadata endpoint:
Download lastest IdP metadata, for example, https://idp.int.identitysandbox.gov/api/saml/metadata2021 for login.gov sandbox IdP, or https://secure.login.gov/api/saml/metadata2021 for login proudction api after cloud.gov go live, and replace `config/login.sandbox.idp.xml` in each CKAN apps.

### To renew CKAN app SP certificates for 10 years (3650 days):
Using the same `openssl` command as above to generate public certificate and private key. Public certificate goes to `vars.[environment].yml` under each CKAN app root folder. Private key will be added as `SAML2_PRIVATE_KEY` secret using `cf update-user-provided-service` command. Update SP certificate at [login.gov sandbox dashboard](https://dashboard.int.identitysandbox.gov/service_providers).

# Other thoughts
1. Once an app gets promoted to login.gov production server, we lost access to manage it, so any change including SP public certificate change needd to go through login.gov supporting channel. This might get improved in the future when login.gov production server supports developer self-management.
2. Any SP certificate change will cause some downtime, during which new login request won't be able to get authenticated. This is due to the  difference between the time when our code gets deployed and when login.gov team updates the SP certificate. To avoid/minimize this downtime, we could have multiple login.gov apps running for each application, and alternate between them when new SP certificate is ready. But each app on login.gov incurs some expense. Or, we could reduce the frequency of SP update by giving new SP certificate longer expiry date, so SP certificate does not have to updated every year.
