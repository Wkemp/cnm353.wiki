# Overview
Cisco's Port-Security feature provides the ability to control access on switchports based on the MAC addresses connecting through the port.  This feature provides protection for several layer 2 attacks such as MAC spoofing, MAC Address table overflow, and unauthorized connections to ports.

Port-security operates on the basic premise of specifying the connection criteria and then specifying an action to take when a violation occurs.

# Configuring Policies
There are several different options that can be configured when securing a port.  It is a good idea to configure a maximum number of MAC addresses that can communicate on the port.  

## Limit Number of MAC Addresses on Interface
The switch will dynamically learn MAC addresses as they appear on the port, track them in a table and count them toward this limit.  **These dynamically learned MAC addresses are stored until the switch is rebooted**.  

If this option is not configured, ***the default value is a maximum of 1 MAC address per port***.
```sh
Switch(config-int)# switchport port-security maximum <n>
```
### Time Limit on Dynamically Learned MAC Addresses
The dynamic entries can also be configured to time out after a certain number of minutes using the command below, allowing new MACs to be learned.  If this option is not configured, it defaults to the value of `0`, meaning the entries never time out:
```sh
Switch(config-int)# switchport port-security aging time <mins>
```
## Whitelist Specific MAC Addresses
Sometimes the MAC addresses that are allowed on the port are already known.  In this case, you can manually specify the MAC addresses allowed on the port with the following command (notice MAC's are specified in groups of 4 separated by a period.  These entries never timeout but can be manually changed.
```sh
Switch(config-int)# switchport port-security mac-address <xxxx.xxxx.xxxx>
```
## Sticky MAC Option for Interface
Sometimes the MAC addresses are unknown and you just want to allow a certain number devices that are plugged into a port access, but no other devices beyond that.  This is a common situation where a new site is deployed and computers are being plugged in for the first time (such as in a computer lab). MAC address can be dynamically learned and automatically added to the running configuration using the sticky option.  

The sticky option is similar to the dynamically learned behavior except that it records the MAC addresses in the running configuration.  The idea is that once the MAC addresses are recorded, the running configuration is saved so that the allowed MAC addresses are saved on reboot.

Use the following command to enable the sticky option on an interace:
```sh
Switch(config-int)# switchport port-security mac-address sticky
```
## Enable Port-Security
Once the options are configured, port-security must be enabled.  However, ***the port must first be statically configured as a trunk or access port.***  

Once the mode is statically set, use the following command to enable port-security for the port:
```sh
Switch(config-int)# switchport port-security
```

**NOTE: If you enable port-security without specifying any other options, it will automatically restrict the port to 1 MAC address with a violation mode of ‘shutdown’, so be careful when working with active ports that have more than one device connected, like an IP Phone with a PC passthrough!**

## Example 1
To put this together, let's consider some of examples.  Suppose we only want to allow 2 MAC addresses to communicate on a port and we know what these MAC addresses are.  The configuration would be as shown below:
```sh
Switch(config-int)# switchport port-security maximum 2
Switch(config-int)# switchport port-security mac-address abcd.1234.5678
Switch(config-int)# switchport port-security mac-address efab.9012.3456
Switch(config-int)# switchport port-security
```
With the configuration above, only the two specified MACs would ever be able to communicate on the port without creating a violation.

## Example 2  
Let's consider another example where we DON'T know the MAC addresses, in which case we just want the first 2 MAC addresses that communicate on the port to be permanently learned.  
The configuration below would be used:
```sh
Switch(config-int)# switchport port-security maximum 2
Switch(config-int)# switchport port-security mac-address sticky
Switch(config-int)# switchport port-security
```
With the configuration above, the switch would auto-add the first 2 MACs it sees into the config.  The first two devices that show up on the port will have their MAC address added to the running configuration.  If you reboot the device without saving the running config, those added MAC addresses would be lost, but saving the running config will cause those two dynamically added MAC addresses to persist on reboot.  

## Example 3
Let’s consider one more example where we just want to limit the port to 2 MAC addresses at a time, but we don’t care what the MAC addresses are.  
The configuration below would be appropriate:
```sh
Switch(config-int)# switchport port-security maximum 2
Switch(config-int)# switchport port-security aging time 5
Switch(config-int)# switchport port-security
```
With this configuration, the first 2 MACs seen on the port are dynamically added to the switch, but if they are inactive after 5 minutes, they will be removed from the list and another MAC addresses can take their place.  This is good for keeping people from plugging a hub into a port and connecting several devices to the port.


# Configuring Violations

## Violation Modes
Violation modes define the action that occurs when a port-security policy is broken.  
There are three different violation types:

<dl>
 <dt>Shutdown</dt>
 <dd>Shuts the port down.  This is the default violation type if no other is configured.</dd>
 <dd>When this violation occurs, you can re-enable the port by issuing the shutdown and then no shutdown command on the port </dd>
  <dt>protect</dt>
  <dd>Denies frames on the port that violate the policy but still allows the valid frames through.</dd>
  <dt>restrict</dt>
  <dd>Same as protect, but also generates syslog messages.</dd>
</dl>

## Configure a Violation Policy
To configure a violation policy for the port, use the following command:
```sh
Switch(config-int)# switchport port-security violation <type>
```

# Clearing MAC Addresses
There are times where you need to remove MAC addresses that have been manually set or learned on a port with the sticky command.  This command can be used to clear the learned MAC Addresses on the system, based on how it was learned or configured:
```sh
Switch# clear port-security {all|dynamic|sticky|configured}
```
You can choose which type of learned MAC address to clear or you can choose to clear all MAC addresses known by port-security.  
**This clears the MAC address regardless of interface.**

# Verification

## Verify Port Status
After configuring port-security, you can verify the settings and status of a port using the following command:
```sh
Switch# show port-security interface <int>
```
This command will produce output as shown below, which will show if port-security is enabled, the status of the port, the violation mode configured, the aging time, the times a violation has occurred, and more.  When the port is in normal status, it should show port status `secure-up`.  If the ‘shutdown’ violation type is configured and is triggered, the port status will change to `secure-down`.  The violation types `restrict` and `protect` will not change the port status, but will increment the security violation count.
```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
```
## Verify Learned MAC Addresses
You can also see what MAC addresses are learned on a port with the command below:
```sh
Switch# show port-security address
```
The output of this command, shown below, reveals the MAC addresses known by the system, how they were learned, and the interface on which they were learned.  The last column would show the remaining time if aging were configured before the MAC address is removed.  On Packet Tracer, this column always seems to show a dash, but the MACs will still timeout after the specified amount of time nonetheless.
```
			Secure Mac Address Table
-------------------------------------------------------------------------------
Vlan	Mac Address		Type				Ports			Remaining Age
								(mins)
----	-----------	----			-----		-------------
30	0090.003C.1231	SecureSticky		GigabitEthernet1/0/1		-
30	0090.90BA.12B3	DynamicConfigured		GigabitEthernet1/0/1		-
30	00D0.1105.53F1	DynamicConfigured		GigabitEthernet1/0/1		-
------------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 2
Max Addresses limit in System (excluding one mac per port) : 1024
```

## Trunk Port Security
If looking for info about trunk port security visit the[Trunk Port Security](https://github.com/Wkemp/cnm353/wiki/VLANs-and-Trunk-Ports#trunk-port-security) section of [VLANS and Trunk Ports wiki page](https://github.com/Wkemp/cnm353/wiki/VLANs-and-Trunk-Ports) 