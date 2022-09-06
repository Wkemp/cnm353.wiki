# Switch config

## enable mode config term access
```
enable
conf term
```

## set hostname
```
hostname <hostname>
```

## setting up vlans on switch
```
Switch# conf t
Switch(config)# vlan <vlan_id>
Switch(config-vlan)# name <vlan_name>
Switch(config-vlan)# end
```

## check vlans on switch
```
Switch# show vlan
```

## Configure switchport to access vlan
```
Switch(config)# interface <interface_name>
Switch(config-int)# switchport access vlan <vlan_id>
```

## VLAN Trunking Protocol (VTP)
Cisco's VLAN Trunking Protocol is a proprietary protocol that allows switches to share their VLAN database with other switches.  This is accomplished by creating a VTP Domain with one or more VTP Domain Servers which serve as controllers for the VTP Domain.  The VTP domain name is unrelated to your device's fully-qualified-domain-name, FYI.  Any switches that join this domain as clients will receive VLAN database updates from the server for that domain.  In order for a switch to join to an existing domain, the switch needs to be directly connected to another device in that domain, the switch should be configured with the same VTP domain and the switch needs to be in 'Client' mode.
This is a simple way of maintaining a consistent VLAN database but can be a security hole allowing an attacker to retrieve a complete VLAN list by joining a domain.  It is possible but not necessary to require a password to join a VTP Domain, but this password is stored plaintext in the vlan.dat configuration file for VTP versions 1 and 2 or it can be hidden in VTP version 3.  However, this is only relevant for those who have access to the switch config file, the password itself is not passed across the network, only the MD5 hash of the password is sent to a neighboring device.

### To configure VTP on a switch, use the following commands:
```
Switch(config)# vtp domain <vtp_domain_name>
Switch(config)# vtp version <version#>
Switch(config)# vtp password <password>
Switch(config)# vtp mode <client|server>
```
#### Note: Packet Tracer does not support VTP version 3.
### VTP details, such as the operating mode and domain, can be checked with the following command:
```
Switch# show vtp status
```

## Configuring VLANs on Switches
In order for a VLAN ID to be used on a switch, it must be created in the local VLAN database on the switch at the global level.  This database keeps track of all the valid VLANs known by the switch.  It's a good idea, but optional, to name the VLAN when it's created since the numerical ID's don't tell much about the network.  
```
Switch# conf t
Switch(config)# vlan <vlan_id>
Switch(config-vlan)# name <vlan_name>
Switch(config-vlan)# end
```
### Show all VLANs on a switch
This shows VLANS along with their name, active or disabled, and which ports are a member of that VLAN.  This command is useful to verify which VLANs have been created on a switch.
```
Switch# show vlan
```
### Assign VLAN to switchports
With this command series, the chosen switchport will now be configured to tag packets with the specified VLAN.
```
Switch(config)# interface <interface_name>
Switch(config-int)# switchport access vlan <vlan_id>
```
### Trunk Ports
When passing multiple VLANs between switches and routers, it’s necessary to configure the link as a trunk link on the switch.  
#### Configure a trunk port/link:
```
Switch# conf t
Switch(config)# interface <interface_name>

Switch(config-int)# switchport trunk encapsulation dot1q  - this command may not be needed in some versions of switch

Switch(config-int)# switchport mode trunk
```