# SNMP
### Simple Network Management Protocol
* Usually the least common denominator for Network management.
* Version 1 & 2 are not secure.
* Version 3 supports encryption, but many legacy devices do not support it.
### The Three Components
* Managed Device
* SNMP Service/Agent (running on the device)
* Network Management System
### Management Information Base (MIB)
* Contains a hierarchical list of Object Identifiers (OIDs)
### Ports and Protocols
* pfsense supports SNMP
* Uses port 161/UDP to listen
* An external system will use an SNMP client to query for SNMP-based information
* Follows a Client->Server Pull Method
* Both Get and Set Requests are supported
# Lab 001 - SNMP
This lab involves configuring web01 and installing SNMP tools on most devices.
## Configuring Web01 - CentOS 7
1. Configure IP addressing manually on web01
2. Set web01's hostname using hostnamectl ```web01-joseph```
3. Add a new sudo user ```joseph.fustolo```
### Other initial configuration changes
1. Add web01 to ad01's DNS records (via mgmt01)
2. Enable SNMP on pfSense
  * Select Services > SNMP
  * Change the community string to something unique ```notacommunitystring```
  * Change the bind interface to LAN
  * Use your name for the system contact ```joseph```
  * Click the refresh button in the top-right (colored in green) to restart the service
## Nmon01 - CentOS 7
1. Configure IP addressing
2. Set hostname using hostnamectl ```nmon01-joseph```
3. Add a new sudo user ```joseph.fustolo```
4. Add this machine's IP to the DNS records
5. Prevent SSH access to root
  * Edit /etc/ssh/sshd_config
  * Uncomment ```#PermitRootLogin``` and set to ```no```
6. Attempt to access via PuTTY or Powershell from mgmt01
## Installing SNMP
1. On nmon01, install and test the SNMP client 
  * Install: ```sudo yum install net-snmp-utils```
  * Test: ```snmpwalk -Os -c <community_string> -v2c <fw01-hostname> system```
2. On web01, install snmpd ```sudo yum install net-snmp-utils net-snmp```
  * Make a backup of the snmpd.conf file ```cp /etc/snmp/snmpd.conf ~/snmpd.conf.backup```
  * Create a new snmpd.conf that contains the following:

```bash
com2sec myNetwork 10.0.5.0/24 <community_string>
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
```
3. 