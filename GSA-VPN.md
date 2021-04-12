The BSP environments are only accessible from the GSA VPN.

If you have GSA Furnished Equipment (GFE), we recommend using [AnyConnect](https://handbook.18f.gov/anyconnect/) to access the VPN directly.

Alternatively, Citrix VDI is a virtual desktop provided by GSA. The virtual desktop is a Windows machine on the GSA VPN, allowing access to the BSP environments. The [GSA Insite](https://insite.gsa.gov/employee-resources/information-technology/do-it-yourself-self-help/telework-technology/citrix/citrix-and-citrix-workspace) describes how to request access to Citrix.


## Setting up SSH on the Virtual Desktop

On the Virtual Desktop, download the following Putty 64 bit executables (found [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)): `putty.exe`, `pageant.exe`, `puttygen.exe`. Put these executables somewhere conveniently accessible, probably on Desktop.

Copy your private SSH key to the Virtual Desktop (this is the private key paired with the public key you added to [GSA/datagov-deploy](https://github.com/GSA/datagov-deploy) Ansible vault). You may use the Citrix application tools to copy this file over (located at the top-center of the application).

Next use the Putty keygen tool (PUTTYGEN) to convert your SSH key to PPK format. Double click the file downloaded to start. From the menu, select "Conversions" -> "Import key". Select your the private SSH key. You will be prompted for your SSH passphrase.

![PuttyGen dialog](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/puttygen.png)

The key fingerprint should match the fingerprint of your private key.

    $ ssh-keygen -l -E md5 -f ~/.ssh/id_rsa
    2048 MD5:39:05:62:65:35:0c:1b:c5:a2:63:e1:f1:61:0a:5d:77 me@example.com (RSA)

Click "Save private key" to save the converted PPK file.

Configure Putty to connect to the [jumpbox](https://github.com/GSA/datagov-deploy#environments) using your converted SSH key and your username. First, enter the jumpbox host under Host Name (complete list is in the [Readme](https://github.com/GSA/datagov-deploy#environments)).

![Putty dialog showing host name](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/putty-session.png)

Under "Connection" -> "Data", enter your username under auto-login username. This is the same username you added to GSA/datagov-deploy vault.

![Putty dialog showing Connection Data settings](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/putty-connection-data.png)

Under "Connection" -> "SSH" -> "Auth", browse for your private SSH key (in PPK format). Also select the `Allow agent forwarding` box.

![Putty dialog showing SSH auth settings](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/putty-connection-auth.png)

Under "Session", enter a name for the session under "Saved Sessions", e.g. Data.gov staging. Then click Save.

![Putty dialog showing saved sessions](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/putty-session.png)

You can repeat these steps for each BSP environment (production and staging). **At this point, you may want to set a color for the different environments so you know if you are on staging or production**. Select a session, then click Load. Then click Open to launch the session. You will be prompted for your SSH key passphrase.

![Putty dialog showing saved sessions](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/putty-password-prompt.png)

## Setting up SSH key forwarding

To setup your key to be utilized by Linux in the SSH forwarding, we need to utilize the pageant executable. First start pageant by double clicking on the file that was saved (if it is already started, you will get a notification saying `Already Running`). Next, go to the System Tray in the bottom right of Windows and find the Pageant Icon. Right click, and select Add Key. Then browse to your private key file and select. The jump box (among others) will now pick up your key and you should be able to access other servers via SSH from the jump box.

## [Optional] Keep PuTTY sessions

_[Update] This seems to be unnecessary now. PuTTY sessions are persistent now._

Windows keeps PuTTY sessions in its registry. It is lost every time you log off the Windows virtual desktop. Here is the way to save the session data so you don't have to re-enter the data over and over. 

1. Setup your putty session with everything you want saved (production and staging).

2. Click on **Start** and then type **cmd** to open Command Prompt window, and enter the following command to run.
```
   regedit /e "%USERPROFILE%\datagov-putty.reg" HKEY_CURRENT_USER\Software\Simontatham\PuTTY\Sessions
```

3. Click Windows **File Explorer** and type %USERPROFILE% in the address bar. Or equivalently go to folder `C:\Users\[your-user-name]`. You will see the file `datagov-putty.reg` created in step 1. Move the file to your Desktop.

4. Next time you log into the new virtual desktop session, double click the file `datagov-putty.reg` on your Desktop, your putty sessions will be auto imported. No more typing. 

## Transfer files between BSP hosts and your local machine

First, go to putty.org and follow the download link to download [pscp.exe](https://the.earth.li/~sgtatham/putty/latest/w64/pscp.exe) 64-bit (an SCP client, i.e. command-line secure file copy) to your Citrix DVI Windows VM machine. Save to exe file to your **Desktop**. Also make sure your PuTTY private key file `id_rsa.ppk` is saved on your Windows Desktop.

Here are the steps to transfer a file from a BSP host to your local machine. For example, there is a file on `catalog-web1p:/tmp/trendmicro.deb`.


1. SSH into datagov-jumpbox1p. Use rsync/scp to copy file from host catalog-web1p to jumpbox. 
```
rsync catalog-web1p:/tmp/trendmicro.deb /tmp/
```
The file `trendmicro.deb` is now copied to jumpbox as `/tmp/trendmicro.deb`. Make sure your Linux user have read access to it.

2. On your Windows, Type `cmd` in the search bar, it will bring up **Command Prompt**.

3. Type following commands into the Command Prompt.

```
set DESKTOP=%UEMProfileArchives%
set DESKTOP=%DESKTOP:archives=Desktop%
set DESKTOP=%DESKTOP:ProfSZ=RedirSZ%

%DESKTOP%\pscp.exe -P 22 -i %DESKTOP%\id_rsa.ppk your-user-name@datagov-jump2p.prod-ocsit.bsp.gsa.gov:/tmp/trendmicro.deb %DESKTOP%\
```

![pscp.exe Command](https://raw.githubusercontent.com/GSA/datagov-deploy/develop/docs/images/pcsp-exe.png)

4. Now the file is saved to your Windows Desktop. You can transfer it to your local machine using Google Drive, or even email it to yourself.

5. If you want to transfer file from local to BSP hosts, reverse the steps 1-4. The pscp.exe command to use:
```
%DESKTOP%\pscp.exe -P 22 -i %DESKTOP%\id_rsa.ppk %DESKTOP%\trendmicro.deb your-user-name@datagov-jump2p.prod-ocsit.bsp.gsa.gov:/tmp/
```