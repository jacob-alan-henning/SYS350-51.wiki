**Vcenter**
1. Login to the vSphere remote admin page
2. Go to upgrades on the left hand menu
3. Select the latest update and then install it

**ESXI**
1. SSH in the appliance as root
2. Enter "esxcli software profilr update -p"_ the version that you want to update to "-d" 
the URL to get it