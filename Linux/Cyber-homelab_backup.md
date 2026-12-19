# CyberSecurity Homelab Architecture

## Switch Setup
1. Enter Cisco Catalyst 2960 by: sudo screen /dev/ttyUSB0 9600
2. Type:
	a. Configure Terminal
	b. vlan <number>
	c. name <e.g: name "management/lab_services/sandbox">
	d. Enter to save the configuration and return back to the: switch#
	e. "write memory" to save all the configuration
	f. Configure terminal: to configure the port to the respective vlan
	g. interface GigabitEthernet0/1 and Enter
	h. switchport mode trunk and "Enter"
	i. interface FastEthernet0/2 (proxmox)and "Enter"
	j. switchport mode access and  "Enter"
	k. switchport access vlan20/30 and "Enter": to assign vlan and port
	l. Exit and "write memory"
	*show ip interface brief: To check all port configuration
	*show vlan brief: showing all vlan in the switch

## pfsense Setup
1. Configuration spec:
	* Single File
	* 1 Processor and 1 Core
	* 2GB of RAM
	* Virtual Network Adapter:
		* Bridged = WAN
		* NAT = VLANs
	* Default keymap and select Auto (ZFS) for disk setup
## Error and Troubleshoot
1. Pfsense configuration for Virtual Network Adapter
	* Error is when its unable to add bridge as there are no unbridged host network adapter
		- Changing the adapter of VLANs to NAT in order for pfsense routing VLAN traffic cleanly
