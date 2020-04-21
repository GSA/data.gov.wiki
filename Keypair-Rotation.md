This document describes what secret credentials we maintain and how to rotate them.

- [Ansible Vault key](#ansible-vault)
- [SSH root keys](#ssh-root-keys)
- [[TLS SSL Certificates]]

## Ansible Vault

You'll need both the existing key and the new key. Run this command in `datagov-deploy`. 
`find . -name vault.yml | xargs ansible-vault rekey`

Vault re-keys should be done as a [hotfix](https://github.com/GSA/datagov-deploy/blob/develop/CONTRIBUTING.md#hotfixes) to minimize the chance of merge conflicts within vaults and so all branches (`master` and `develop`) aren't using multiple key versions.


## SSH root keys

The [root ssh keys](https://drive.google.com/drive/folders/10-hk-IqA0jQAW6727pKmW46EF-nHiNLr) allow access to the `ubuntu` user. These keys are only used for the initial provision of the jumpbox. After that, operators use their personal keys to access all hosts.

1. Generate a new SSH key. When prompted, set a 16+ character password. For the comment, use the key name (datagov-environment-vX).

       $ ssh-keygen -f ~/.ssh/datagov-environment-vX

1. Upload the private and public keys to the shared [Drive](https://drive.google.com/drive/folders/10-hk-IqA0jQAW6727pKmW46EF-nHiNLr). Share the password with teammates over a secure channel.
1. For BSP environments (production and staging), create a [[Service Now | BSP requests]] ticket to update the 
   SSH key in the CloudFormation templates. Attach the public key to the ticket. BSP does not need the private key.
1. For AWS Sandbox environments, import the key in the AWS Console. Update the keypair name in [datagov-infrastructure-live](https://github.com/GSA/datagov-infrastructure-live).