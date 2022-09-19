# VLANs
## Configuring VLANs on Switches
In order for a VLAN ID to be used on a switch, it must be created in the local VLAN database on the switch at the global level.  This database keeps track of all the valid VLANs known by the switch.  It's a good idea, but optional, to name the VLAN when it's created since the numerical ID's don't tell much about the network.  

## Configuration Commands
```
Switch# conf t
Switch(config)# vlan <vlan_id>
Switch(config-vlan)# name <vlan_name>
Switch(config-vlan)# end
```
## Show all VLANs on a switch
This shows VLANS along with their name, active or disabled, and which ports are a member of that VLAN.  

This command is useful to verify which VLANs have been created on a switch.
```
Switch# show vlan
```
## Assign VLAN to switchports
With this command series, the chosen switchport will now be configured to tag packets with the specified VLAN.
```
Switch(config)# interface <interface_name>
Switch(config-int)# switchport access vlan <vlan_id>
```

# Trunk Ports

## Setup Trunk Ports
When passing multiple VLANs between switches and routers, it’s necessary to configure the link as a trunk link on the switch.  

### Configure Trunk on Interface
```
Switch# conf t
Switch(config)# interface <interface_name>
Switch(config-int)# switchport trunk encapsulation dot1q  **this command may not be needed in some versions of switch**
Switch(config-int)# switchport mode trunk
```
## Set Native VLAN on trunk
Trunk ports pass frames with their VLAN tags, but what happens with it encounters a frame without a VLAN tag?  
<p align="center">
<img alt="native_vlan_diagram" src="https://user-images.githubusercontent.com/20567256/191049779-2112ed4a-e709-4f4f-b598-44a3ee06c32a.png"/>
</p>
This is where the Native VLAN comes into play.  The Native VLAN specifies what VLAN tag an untagged frame should receive.  This is necessary for the frame without a tag to pass across a trunk port.  

By default, the native VLAN is set to VLAN ID 1 for trunk ports, **but it can and should be changed using the command below.**
```
Switch(config-int)# switchport trunk native vlan <vlan_id>
```
***It's best to set this to some VLAN ID that will never be used on the network but not VLAN ID 1***, since this is the default.  It's a bad idea to set it to a used VLAN ID because any untagged traffic will then be placed into that VLAN, causing a potential security issue.

It's also important to note that the **Native VLAN should match on BOTH sides of a trunk link**.  Sometimes the trunk will work if they don't match, but at minimum it will throw errors about a Native VLAN mismatch.

# Trunk Port Security
A trunk port, by default, will pass any VLAN tag across the trunk link.  To create a secure trunk link and prevent unauthorized VLAN tags from being passed across it, the trunk link must restrict the allowed VLANs.  There are two ways to do this, by only allowing certain VLANs or by only blocking certain VLANs.

## Allowing/Removing VLANs
When using the VLAN allow statement, ONLY the specified VLAN IDs will be allowed across a trunk link.  Stated another way, ALL other VLAN IDs will be dropped at the trunk, so use this command with EXTREME caution in live networks.  The initial command to set the allowed VLANs is:

### Initial allow VLANs on Trunk
```
Switch(config-int)# switchport trunk allowed vlan <vlan_id_list>
```
This list can be specified use a hyphen for a range of VLAN ID's, a comma for a separated list, or a combination of the two.

### Allow Additional VLANs on Trunk
**To add more VLANs to this list, BE SURE to use the 'add' keyword to append them to the existing list for that trunk port.**  Without using the 'add' keyword, the existing list will be completely wiped out and replaced by the new list.
```
Switch(config-int)# switchport trunk allowed vlan **add** <vlan_ids_to_add>
```
### Remove VLANs from Trunk
To remove VLANs from an existing list, use the 'remove' keyword:
```
Switch(config-int)# switchport trunk allowed vlan remove <vlan_ids_to_remove>
```

##### Warning: USE ADD keyword!!!
It cannot be stressed enough that once the initial vlan allow command has been set on a trunk port, using it again with a different set of ID's will COMPLETELY WIPE the original list off the port.  To illustrate, consider the command sequence below:
```
Switch(config-int)# switchport trunk allowed vlan 10-20,99,100-110,199

Switch(config-int)# switchport trunk allowed vlan 50
```
The results of these commands is that ONLY VLAN 50 is allowed across the trunk link.  It is a subtle but extremely important distinction to use the 'add' keyword.  Many network administrators have brought down their network by forgetting to use the 'add' keyword.

### Pruning VLANs
While allowing VLANs works like a whitelist, pruning VLANs works like a blacklist, restricting the specified VLANs from crossing a trunk link.  To prune VLANs, use the following command:
```
Switch(config-int)# switchport trunk pruning vlan <vlan_id_list>
```
After entering the command above, any frames that attempt to cross the link with the listed VLAN ID's will be dropped.  
**Note:** VLAN pruning is not supported in Packet Tracer.

# VLAN Routing
Enable routing on a multi-layer switch:
```
Switch(config)# ip routing
```

Check Routing Table:
```
Switch# show ip route
```

## Switched Virtual Interfaces (SVI)
<img align="left" alt="svi_diagram" src="https://user-images.githubusercontent.com/20567256/191052676-5b3005a1-de62-4725-bbd1-2581db12ce43.png" height="120px" />
An SVI, also called a VLAN interface, is a virtual interface that exists within a VLAN.  If you think of the switch as a router instead, you can think of an SVI as adding a new virtual port to your router that is plugged into the corresponding VLAN network.  Whatever IP address you assign to the SVI becomes a node inside that VLAN and can be used as a default gateway for devices in the VLAN when combined with routing functions

### Setup Switched Virtual Interface (SVI)
**First, configure the VLAN on the switch** 
Then to setup the SVI with the following:
```
Switch# conf t
Switch(config)# interface vlan <vlan_number>
Switch(config-int)# ip address <ip> <subnet_mask>
Switch(config-int)# no shutdown
```
## Routed Ports on Switches
<img align="left" alt="router_on_stick" height="250px" src="https://user-images.githubusercontent.com/20567256/191053244-4978ae0c-c948-46a4-afd7-1220381bccbc.png" />
Some multi-layer switches will also allow the physical switch ports to be converted to a routed port.  By default, switchports are in access mode, which is switching mode.  However, a multi-layer switch can turn regular switchports into routed ports, just like a router.  

To change a switchport to a routed port, use the following commands:
```
Switch# conf t
Switch(config)# interface <interface_name>
Switch(config-int)# no switchport
Switch(config-int)# ip address <ip> <subnet_mask>
```

<br/>
<br/>

# Best Practices
1. Make VLANs before configuring them on ports
2. Use "do <command>" to run a command from config term context while in another context
    ##### Example:
    ```
    do show ip int brief
    ```