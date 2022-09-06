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
### Configure Trunk on Interface
```
Switch# conf t
Switch(config)# interface <interface_name>
Switch(config-int)# switchport trunk encapsulation dot1q  **this command may not be needed in some versions of switch**
Switch(config-int)# switchport mode trunk
```
### Set Native VLAN on trunk
The Native VLAN specifies what VLAN tag an untagged frame should receive.  This is necessary for the frame without a tag to pass across a trunk port.  By default, the native VLAN is set to VLAN ID 1 for trunk ports, **but it can and should be changed using the command below.**
```
Switch(config-int)# switchport trunk native vlan <vlan_id>
```
It's best to set this to some VLAN ID that will never be used on the network but not VLAN ID 1, since this is the default.  It's a bad idea to set it to a used VLAN ID because any untagged traffic will then be placed into that VLAN, causing a potential security issue.
It's also important to note that the **Native VLAN should match on BOTH sides of a trunk link**.  Sometimes the trunk will work if they don't match, but at minimum it will throw errors about a Native VLAN mismatch.
