# Overview
Attackers can leverage DHCP to perform man-in-the-middle attacks on the local network.  Attackers will place a DHCP server on the local subnet and hand out DHCP leases that are valid for the local subnet, but will assign themselves as the router to cause clients to send their traffic to the attacker's machine as the gateway. Rogue DHCP servers like this can be circumvented by way of DHCP snooping.  DHCP snooping is a Cisco Catalyst feature that determines which switch ports can respond to DHCP requests. It enables only authorized DHCP servers to respond to DHCP requests and distribute network information to clients
Part 1: Configuration
To configure DHCP snooping, first identify which port should received DHCP requests, which would be any port that has an upstream DHCP server, such as trunk ports.  In a normal scenario, a regular access port should never be responding to DHCP requests.  
To configure DHCP snooping, it must first be enabled globally on the device and assigned to VLANs.  VLAN's are specified in a comma separated list:
Switch(config)# ip dhcp snooping
Switch(config)# no ip dhcp snooping information option
Switch(config)# ip dhcp snooping vlan <vlans>
Note: The ‘no ip dhcp snooping information option’ command disables the insertion of Option 82 information into DHCP packets and is a recommended setting.
Once the global commands are entered, the next step is to configure the trusted interfaces over which DHCP responses should be received.  This includes interfaces directly connect to a DHCP server as well as interfaces that connect to other switches, such as trunk ports.  
Switch(config-int)# ip dhcp snooping trust
Once these commands are entered, any other ports besides the trusted ports will not allow DHCP offers through.  It’s important that these commands also be entered in all switches in the topology to prevent an attacker from attaching a DHCP server upstream.
Part 2: Verification
You can verify that DHCP snooping is properly enabled using the following command:
Switch# show ip dhcp snooping
This will show if it is enabled, which interfaces are trusted DHCP sources, what VLANs it is enabled on, and that option 82 insertion has been disabled, as shown in the output below:
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs: 1
DHCP snooping is operational on following VLANs: none
Smartlog is configured on following VLANs: none
Smartlog is operational on following VLANs: none
DHCP snooping is configured on the following L3 Interfaces:

Insertion of option 82 is disabled
   circuit-id default format: vlan-mod-port
   remote-id: 0521.634E.1235 (MAC)
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Verification of giaddr field is enabled
DHCP snooping trust/rate is configured on the following Interfaces:

Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/1/1       yes        yes             unlimited       
  Custom circuit-ids:
