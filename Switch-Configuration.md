# Basic Switch Config

### Enable mode then Config term access
```
enable
conf t
```

### Set switch hostname
```
hostname <hostname>
```

# VLANs
## Configuring VLANs on Switches
In order for a VLAN ID to be used on a switch, it must be created in the local VLAN database on the switch at the global level.  This database keeps track of all the valid VLANs known by the switch.  It's a good idea, but optional, to name the VLAN when it's created since the numerical ID's don't tell much about the network.  
```
Switch# conf t
Switch(config)# vlan <vlan_id>
Switch(config-vlan)# name <vlan_name>
Switch(config-vlan)# end
```
## Show all VLANs on a switch
This shows VLANS along with their name, active or disabled, and which ports are a member of that VLAN.  This command is useful to verify which VLANs have been created on a switch.
```
Switch# show vlan
```
## Assign VLAN to switchports
With this command series, the chosen switchport will now be configured to tag packets with the specified VLAN.
```
Switch(config)# interface <interface_name>
Switch(config-int)# switchport access vlan <vlan_id>
```
## Setup Trunk Ports
When passing multiple VLANs between switches and routers, it’s necessary to configure the link as a trunk link on the switch.  
#### Configure a trunk port/link:
```
Switch# conf t
Switch(config)# interface <interface_name>
Switch(config-int)# switchport trunk encapsulation dot1q  **this command may not be needed in some versions of switch**
Switch(config-int)# switchport mode trunk
```