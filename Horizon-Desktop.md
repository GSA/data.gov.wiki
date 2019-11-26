VMWare Horizon Desktop is a virtual desktop provided by GSA. The virtual desktop is a Windows machine on the GSA VPN, allowing access to the BSP environment.

If you have GSA Furnished Equipment (GFE), we recommend using [AnyConnect](https://handbook.18f.gov/anyconnect/) to access the VPN directly.


## Getting access

The [18F Handbook](https://handbook.18f.gov/vmware-horizon/) describes how to request access to Horizon. You may use the [web interface](https://horizon.gsa.gov/) or the desktop client.


## Setting up SSH

On the Horizon Desktop, download the [portable version](https://portableapps.com/apps/internet/putty_portable) of Putty and follow the instructions for installation.

Copy your SSH key to the Horizon Desktop. Then use the Putty keygen tool to convert your SSH key to PPK format.

Configure Putty to connect to the [jumpbox](https://github.com/GSA/datagov-deploy#environments) using your converted SSH key and your username.

Save the configuration. You can repeat these steps for each BSP environment (production and staging).