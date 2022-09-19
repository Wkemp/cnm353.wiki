# Overview 
Spanning Tree Protocol (IEEE 802.1d) was created as a means of scanning networks of switches with redundant paths in order to identify and eliminate any potential loops.
  
<img align="left" alt-text="stp-diagram" src="https://user-images.githubusercontent.com/20567256/190953562-ade34c4b-6e0f-4c96-9b3f-4db9e01d0a11.png">

## Why STP is Important
Imagine the diagram on the left. In this network design, if all paths were enabled, it would be possible for Switch B to identify its path to Switch A as going through Switch C (imagine the bandwidth of this link is greater than the direct link). Likewise, it is possible for Switch C to identify its path to Switch A as passing through Switch B. In this situation, if Switch C or D sent a frame that was destined for Switch A, it would get stuck in a switching loop between switches B and C.

In order to prevent this from happening, Spanning Tree protocol makes use of **Bridge Protocol Data Units** (BPDU) that are allow the switches to recognize the existence of the redundant links and tell Switch B or Switch C to disable one of the links and only use the most efficient one.  

***With the introduction of VLANs, Spanning Tree is now performed on a per-VLAN basis.***

# Root Bridges
Spanning Tree Protocol centers largely on the idea of Root Bridges.  

## Priority
**Given any topology, the switch with the lowest _Priority ID_ is selected as the root bridge.**  
If all switches have the same Priority ID, then the switch with the lowest MAC Address is chosen as the root bridge. 

Valid Priority ID's are 0 to 61440, specified in increments of 4096, with the default Priority ID being configured as 32768.  To increase the odds of a switch becoming the root, the Priority ID should be configured lower than all other switches on the network.  

## Priority Configuration
Priorities are configured on a per-VLAN basis and are configured with the following command:
```sh
Switch(config)# spanning-tree vlan <VLAN#> priority <N>
```
### Static Primary/Secondary
Alternately, if there is a particular switch that should always be the primary/secondary for a topology, the following commands can be used as well.
```sh
Switch(config)# spanning-tree vlan <VLAN#> root {primary|secondary}
```
***WARNING: Changes in Priority ID's can trigger a total STP topology change which could bring down your network, especially if it results in the root bridge changing.***

It is best practice to designate and configure your root bridges such that no other switch can become a root bridge.  The primary spanning tree attack involves an attacker attempting to take over as the root bridge.  **Disabling DTP is your best bet in preventing this attack** but setting the Priority ID's appropriately is also important to ensure stability of the network.

# Root Guard
**Root guard** is another option to help prevent rogue switches and spoofing. Root guard can be enabled on all ports on a switch that should never be root ports. It is normally enabled only on ports connecting to edge switches where a superior BPDU should never be received.  ***Redundant links should NOT have root guard configured on them, because if one of the links fails, the other link would need to become the path to the root bridge.***

## Enabling Root Guard
To enable root guard on a port, use the following command:
```sh
Switch(config-int)# spanning-tree guard root
```
## Confirm Root Guard is Enabled
Once root guard is enabled, you can check for any ports that are receiving superior BPDU's (those with a lower Priority ID than the current root bridge) using the following command _(this command is NOT available in Packet Tracer)_:
```sh
Switch# show spanning-tree inconsistentports
```

# Portfast
Normally Spanning Tree Protocol takes 30 seconds to move from the Listening state to the Forwarding state.  This process can be sped up by causing a port to move immediately to the Forwarding state instead.  This would be a problem if the port were a link to another switch because there would be no checks for switching loops.  

Therefore, ***Portfast is a technology that should ONLY be used on Access ports.***  

## Configure Portfast
To configure Portfast on a switchport, **first ensure the port is in access mode**, then use the following command:
```sh
Switch(config-int)# spanning-tree portfast
```

You will receive a warning letting you know this should never be configured on trunk links and it claims it will only be in effect while the port is in access mode.  But make sure the port is in access mode anyway!
There is a caveat to this, however.  

Even if the port is in access, it is still possible to create a switching loop on the VLAN the port is configured in if a switch were plugged into two of these ports.  To solve this issue, we use _BPDUGuard_.

# BPDUGuard
**Bridge Protocol Data Units** (BPDU) are frames that switches use for Spanning Tree protocol operations.  When a port receives a BPDU, it assumes that a switch has been plugged into the topology and begins to perform Spanning Tree operations.  However, if the port is in Portfast mode, Spanning Tree is effectively disabled, so the potential for a switching loop exits.  
<dl>
<dt>BPDUGuard</dt>
<dl>Allows a switch to automatically disable a port when it receives BPDU's.</dl>
</dl>
Combining this with Portfast provides a safe way of allowing ports to come up quickly while still maintaining the stability of the network against accidental switch loops. 
 
When a port with BPDUGuard enabled receives a BPDU frame, the port will go into an `err-disabled` status and shutdown.  Ports can be configured to recover automatically, or they can be re-enabled by shutting/unshutting the port manually.  

## Enable BPDUGuard
To enable BPDUGuard, use the following command:
```sh
Switch(config-int)# spanning-tree bpduguard enable
```

## Disable BPDUGuard
To disable BPDUGuard, use this command:
```sh
Switch(config-int)# spanning-tree bpduguard disable
```

# Enable Auto-Recovery
To enable auto-recovery of err-disabled ports from BPDUGuard, use this command _(this command is NOT available on Packet Tracer)_:
```sh
Switch(config)# errdisable recovery cause bpduguard
```
**Note:** BPDUGuard should not be configured on trunk links or they will never work!

# Verify STP
The following command can be used to verify spanning-tree operations:
```sh
Switch# show spanning-tree
```
This command will output the spanning-tree information for all the VLANs of the system.  For each VLAN, it will show the switch's priority for that particular VLAN as well as show what physical ports spanning-tree is checking for that VLAN. If the current switch is the root bridge, it will display `This bridge is the root` as shown in the example below.  Otherwise, it will show the port that the root bridge can be reached through.
```
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    1
             Address     001d.4635.0c80
             This bridge is the root
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    1      (priority 0 sys-id-ext 1)
             Address     001d.4635.0c80
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time 300
```