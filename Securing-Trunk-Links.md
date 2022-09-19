## VLAN Hopping
VLAN Hopping is a blanket term describing any technique that allows an attacker to escape from one VLAN into an unauthorized VLAN.  Trunk links are a critical point to protect to prevent VLAN hopping attacks.  

## Dynamic Trunking Protocol (DTP)
On ports configured to auto-negotiate trunk links using Dynamic Trunking Protocol (DTP or auto trunking), an attacker can send DTP packets or simply plug in their own switch to allow them to specify any VLAN tag they choose.  The best way to prevent a basic VLAN hopping attack is to explicitly disable trunking on all ports except the ports that specifically require trunking.

### Disable DTP Negotiation
To disable DTP negotiation on an interface, use the following command:
```sh
Switch(config-int)# switchport nonegotiate
```
On the required trunking ports, disable DTP negotiation and _manually_ enable trunking. 

If no trunking is required on an interface, configure the port as an access port, which also disables trunking on the interface.  

## Native VLANs
Trunk ports pass frames along with their VLAN tags, but what happens when it encounters a frame without a VLAN tag?  This is where the Native VLAN comes into play.  The Native VLAN specifies what VLAN tag an untagged frame should receive.  This is necessary for the frame without a tag to pass across a trunk port.  

### Change Native VLAN 
***By default, the native VLAN is set to VLAN ID 1 for trunk ports, but it can and should be changed*** using the command below.

```sh
Switch(config-int)# switchport trunk native vlan <vlan_id>
```

## Double Tagging Attack
An attacker can take advantage of Native VLANs through the use of a technique called double-tagging.  To explain this, refer to the diagram below.  If the attacker resides in VLAN 10, which is also set as the native VLAN of a trunk link, the attacker can craft their frames with two VLAN tags instead of one.  The Attacker will give their frames an outer tag of VLAN 10 (which matches the native VLAN) and then assign a second, inner tag of VLAN 20, corresponding to a target network.  When this frame reaches the trunk link, the native VLAN will strip off the first tag, since it matches the Native VLAN.  Normally when the frame reaches the other side of the trunk link, it would be re-tagged with VLAN 10 via the Native VLAN.  However, when the frame emerges, the switch will notice the frame is already tagged with the second, inner tag of VLAN 20, and forward the frame onto VLAN 20 to the target.  In this way, the attacker is able to escape their VLAN and send traffic to another.

 
![double_tagging_1](https://user-images.githubusercontent.com/20567256/190958667-b627b0ff-9f7c-449f-9199-65cfb2425407.png)
![double_tagging_2](https://user-images.githubusercontent.com/20567256/190958682-184e8b23-114b-4dce-a8ad-406d22fda352.png)

To avoid this situation, it's best to set the Native VLAN to some VLAN ID that can't be used on the network but not VLAN ID 1, since this is the default.  It's also a bad idea to set it to a used VLAN ID because any untagged traffic will then be placed into that VLAN, causing a potential security issue.

It's also important to note that the ***Native VLAN should match on BOTH sides of a trunk link.***  Sometimes the trunk will work if they don't match, but at minimum it will throw errors about a Native VLAN mismatch.
