This week, we configured our initial network environment as well as covered the course expectancies.
# Lab 000 - Routing and Windows
## FW01 - pfSense
The first device I configured was the firewall/default gateway for the network.
1. Select option 1 to assign both the WAN and LAN interfaces. *Note: VLANs are not currently configured.
2. Select option 2 and then option 1 to assign the WAN interface's IP address
    * Disable DHCP IPv4 assignment
    * Use the assigned IP address for the WAN ```10.0.17.101```
    * Enter the CIDR subnet address ```24```
    * Enter the upstream gateway address ```10.0.17.2```
    * Disable DHCP IPv6 assignment
    * Do not enter an IPv6 address
    * Do not revert to HTTP
3. Select option 2 and then option 1 to assign the WAN interface's IP address
    * Use the assigned IP address for the LAN ```10.0.5.2```
    * Enter the CIDR subnet address ```24```
    * Hit Enter to skip the upstream gateway configuration
    * Do not enter an IPv6 address
    * Do not enable the DHCP server function
    * Do not revert to HTTP
## WKS01 - Windows 10
Before performing any configuration changes on the workstation, I first configured a new Local Administrator account.
1. Search for "user" in the taskbar and select "Add, edit, or remove other users"
2. Select "Add someone else to this PC"
3. Provide a new username, password, and configure security questions ```joseph.fustolo-loc```
4. Click the new user and select "Change Account Type" and switch the type to Administrator.
Note: This can also be achieved by accessing lusrmgr.msc in the search bar.

After logging into the new Administrator, I configured the network interface:
1. Search for and open Control Panel
2. In order, select Network and Sharing Center > Network and Sharing Center > Ethernet0 > Properties > Internet Protocol Version 4
3. Set the following network options:
    * Use the following IP address
    * IP address ```10.0.5.100```
    * Subnet mask ```255.255.255.0```
    * Default Gateway ```10.0.5.2```
    * Preferred DNS ```10.0.5.2```
4. Either right-click the start icon and select "System" or right-click "This PC" in File Explorer and select "Properties" to rename the PC ```wks01-joseph```
### FW01 via WKS01
Now that both devices have initial networking, I connected to FW01 by accessing its webpage using its IP and logged in ```https://10.0.5.2```

_It is best practice to change the default password and (optionally) add a new user._

I made the following changes:
1. Select System > General Setup
    * Change the hostname of the device ```fw01-joseph```
    * Change the domain name ```joseph.local```
    * Set the primary DNS server ```8.8.8.8```
2. Select Interfaces > WAN
    * Uncheck the "Block private networks and loopback addresses" box

_Remember to restart the worsktation for the hostname changes to apply!_
## AD01 - Windows Server 2019 CLI
After changing the administrator password (prompted), I configured this machine's network settings using ```sconfig:```
1. Select option 2 to change the machine's hostname ```ad01-joseph```
2. Check option 5 to see if Windows updates are set to "Manual." If not, select this option and change it.
3. Select option 8 to configure networking settings, enter the interface index number (1 by default), and select 1 for the Network Adapter Address
    * The IP will be static
    * Set the IP address ```10.0.5.5```
    * Set the subnet mask ```255.255.255.0```
    * Set the default gateway ```10.0.5.2```
4. Select option 2 while still in the interface menu to configure DNS options
    * Set the Preferred DNS ```10.0.5.2```

_Remember to restart the server for the hostname changes to apply!_
### Installing AD Services
After configuration, I entered powershell (using the command ```powershell```) to install and configure AD services.
1. To install AD services, enter the command: 
```bash
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
2. Install the AD Forest using:
```bash
Install-ADDSForest -DomainName *domain_name*
```
## MGMT01 - Windows Server 2019 GUI
After changing the administrator password (prompted), I configured this machine's network settings by right-clicking the Windows icon, selecting Powershell, and entering ```sconfig:```
1. Select option 2 to change the machine's hostname ```mgmt01-joseph```
2. Check option 5 to see if Windows updates are set to "Manual." If not, select this option and change it.
3. Select option 8 to configure networking settings, enter the interface index number (1 by default), and select 1 for the Network Adapter Address
    * The IP will be static
    * Set the IP address ```10.0.5.5```
    * Set the subnet mask ```255.255.255.0```
    * Set the default gateway ```10.0.5.2```
4. Select option 2 while still in the interface menu to configure DNS options
    * Set the Preferred DNS. This time, set it to the AD server's IP ```10.0.5.5```

_Remember to restart the server for the hostname changes to apply!_