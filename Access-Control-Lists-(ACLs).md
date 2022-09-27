#Access Control Lists (ACLs)
## ACL Basics
Access Control Lists are sets of matching statements which determine whether a particular action should be applied to the traffic being analyzed.  
ACL’s can be applied to 
* Interfaces
* Routing advertisements
* Control plane policies
* And other situations.

## ACL Identifiers
ACL’s are given a numerical identity, called a list number, when they are created, and all rules are configured with that same list number to associate them with that particular ACL.  

There are two types of ACL’s, **standard ACL’s** and **extended ACL’s**, each with their own specific number ranges.

## Building Acess Control Lists (ACLs) with Access Control Entries (ACEs)
To create an ACL, you simply define at least one line, called an Access Control Entry (ACE).  ***To add more ACE's to an ACL, continue to use the same list number as you define the different matching criteria.***  

As these ACE's are configured, they will be added automatically to the **bottom** of the ACL.  

Line numbers are temporarily associated with each ACE and are automatically added in increments of 10.  

For instance, the first line of the ACL is line 10, the second is line 20, and so on.

* To remove any line from an ACL, just retype the command that added the line original, but put 'no' in front of it.

Remember that there is an explicit ***deny-all*** at the bottom of every ACL that has at least one line configured on it.

## Standard ACLs
Standard ACL’s are only able to match based on source IP address.  These ACL’s are perfect for applications such as applying to the VTY line or other input to the device.

_The valid number ranges for Standard ACL’s are 1 to 99, and the expanded ranges also include 1300 to 1999._

### Creating a Standard ACL
Create a standard ACL using the following formated command:
```cisco
    Router(config)# access-list acl-number {permit|deny}{host host-ip|source-network-id wildcard-mask|any}
```
The ACE above creates one line for an ACL broken down as follows:  
+ acl-number must fall in the valid ranges for standard ACL’s
+ select if the match should be permitted or denied from the list
+ set the source IP/network ID, you have the option of using the 'host' keyword to specify a single IP, to specifying a network ID and wildcard mask, or you can specify 'any' to match on any IP.

To continue building this list, more of these ACE's would be created with different match criteria but the same list number, so that all the statements are associated with the same list.  

**REMEMBER:** _Each time an ACE is added, it is added to the bottom of the ACL_

#### Allow traffic from specific network
As an example, consider the requirement of allowing all traffic from the _source network_ `10.0.0.0/24`.  

The standard ACE for this would be:
```sh
	Router(config)# access-list 1 permit 10.0.0.0 0.0.0.255
```

#### Blacklist/Whitelist Deny All/Allow All ACE
Another example is the standard ***'allow all'*** standard ACE.  Which may be used when blacklisting specific traffic.  

When we are defining a blacklist, where we are only blocking specific traffic, this is the typical last statement in the ACL:
```sh
	Router(config)# access-list 1 permit any
```

On the other hand, if we are creating a whitelist, where only certain things are allowed, it is good practice to explicitly define the deny all statement:
```sh
	Router(config)# access-list 1 deny any
```

## Extended ACL’s
Extended ACL's provide many more options for matching.

_The valid number ranges for Standard ACL’s are 100 to 199, and the expanded ranges also include 2000 to 2699._

For each ACE of an extended ACL, you must choose which ***protocol*** to match, choosing from options such as **ICMP**, **TCP**, **UDP**, or by **IP only**.  Depending on which protocol is chosen, the options beyond that will change.  

### Extended ACL using IP
To configure an extended ACL using IP, use the following syntax:
```sh
Router(config)# access-list acl-number {deny|permit} ip source {host host-ip|source-network-id wildcard-mask|any} destination {host host-ip|destination-network-id wildcard-mask|any} [log|log-input]
```

Consider the example where we need to match IP traffic from `10.0.0.0/24` network to host `10.1.1.1`, we would use this statement:
```sh
	Router(config)# access-list 100 permit ip 10.0.0.0 0.0.0.255 host 10.1.1.1
```

### Extended ACL using UDP/TCP
We can also use the **TCP** or **UDP** protocol to further refine our matching to ports using the following syntax:
```sh
Router(config)# access-list acl-number {deny|permit} {tcp|udp} source {host host-ip|source-network-id wildcard-mask|any} [operator port] destination {host host-ip|destination-network-id wildcard-mask|any} [operator port] [established] [log|log-input]
```

#### Keywords

##### Operator
Notice that the operator and port parameters are optional.  You can still just specify a source and destination IP without the port information, and it will just match TCP packets that match that criteria.  

The `operator` option is a boolean operator from the following list:
* lt - Matches ports less than the port specified
* gt - Matches ports greater than the port specified
* neq - Matches ports not equal to the port specified
* eq - Matches exactly the port specified
* range - Matches on any port in the range of ports specified.  When specifying a range, you actually need to supply two ports, separated by a space, as in 'range 100 200' for the range from ports 100 to 200.

##### Established
The `established` keyword matches on any packets with the 'ACK' bit enabled in the TCP header.  This was originally meant to match on traffic that has already completed the 3-way handshake, however, an attacker can easily craft packets that have the ACK bit enabled to match this keyword.  Therefore, ***this option should not be considered a reliable security mechanism.***

##### Log
The `log` statement at the end will cause the device to generate a syslog any time that particular ACE finds a match.  _This is a great way to track traffic or figure out if you are accidentally blocking something you intended to allow._

#### Examples
Let's consider an example where we match IP traffic from `10.0.0.0/24` network to host `10.1.1.1` on **port 443**, where we would use the following statement:

```sh
	Router(config)# access-list 100 permit TCP 10.0.0.0 0.0.0.255 host 10.1.1.1 eq 443
```

This is an example of the `allow all` extended ACE, which is useful for defining a blacklist where we are only blocking specific traffic:
```sh
	Router(config)# access-list 100 permit ip any any
```

For whitelists, where only certain things are allowed, the deny all statement would be:
```sh
	Router(config)# access-list 100 deny ip any any
```

### ACL Sub-Menu
Up to this point, we have only been able to add ACE's to an ACL starting from the top and working to the bottom without being able to insert them into the ACL where we want and have only been able to use numbers to identify our ACL's.  The ACL sub-menu provides remedies for these two limitations while also shortening the commands.  

To enter the ACL sub-menu, simply use the following command syntax:
```sh
Router(config)# ip access-list {standard|extended} {acl-number|acl-name}
```

#### Named ACL's

To create a named ACL, specify an ACL **name** rather than a **number** when entering the ACL sub-menu.  You can choose any name (with certain length and character restrictions) for the ACL.  This provides an easier way of identifying the purpose of an ACL.  For instance, it's difficult to remember that ACL 10 is the ACL used to protect SSH but naming the ACL 'SSH_IN' let's you immediately know the ACL is related to inbound SSH connections.  

**Note** _When naming things in Cisco, it's good practice to use all caps for the names.  Named ACL's must be edited using the ACL sub-menu._

After entering the command, the prompt will change to the ACL sub-menu prompt, ending in either `std-nacl` for standard ACL's or `ext-nacl` for extended ACL's.  Once in the ACL sub-menu, you no longer need to preface the ACE commands with `access-list acl-number`, but simply type `permit|deny` and then the other matching criteria.  ***These will automatically be added to the bottom of the ACL that was chosen when entering the ACL sub-menu.***

#### Inserting ACE's
In order to specify where to insert the ACE, you must first 
1. Enter the ACL sub-menu for the ACL you want to edit.  
2. In the sub-menu, preface the ACE command with the unused line number you want to place it at.
   For instance, if your ACL already has lines number 10, 20, and 30, but you want to put it between lines 20 and 30, you can preface the ACE command with any number between (_but not including_) 20 and 30.  
   
   For example, to insert an ACE at **line 23**, the command would look like the example below:
   ```sh
	Router(config-ext-nacl)# 23 permit TCP 10.0.0.0 0.0.0.255 host 10.1.1.1 eq 443
   ```

You can also reset the ACE numbers for your ACL's. Sometimes when an ACL has been in use for a long time, you can run out of numbers between ACE's, but this command will reset the numbers beginning with the starting number and continuing in the specified increment amount:
```sh
Router(config)# ip access-list resequence {acl-number|acl-name} starting-number increment
```
**Note:** _Packet Tracer does not have the reset ACE numbers command._


#### Deleting ACE's
Normally to delete an ACE using the `access-list` command, you would need to retype the entire ACE command with `no` in front of it.  However, using the ACL sub-menu, you can easily delete an ACE by referencing the **line number**.  Use the `show ip access-list` command to see the line numbers, then once you've identified the line, use this command to remove it (the prompt below is for an extended ACL, but it works for standard ACL's too):
```sh
	Router(config-ext-nacl)# no ace-line-number
```

### Applying ACL’s to an Interface
Once an ACL is configured, it should be applied to an interface.  ACL’s can be applied either _inbound_ or _outbound_, depending on how the traffic should be filtered.  
<img src="https://user-images.githubusercontent.com/20567256/192589510-cb277e8f-ff7f-4503-be5e-acb2e088efc7.png" align="left" height="125px"/>

* ACL’s applied `in` will only apply to traffic that is **received** from the network attached to that particular port.  

* ACL’s applied `out` will only apply to traffic that is **sent out** to the network connected to the port.  

* ACL's applied to `both`, then it will apply to traffic in **both directions**.



To apply an ACL to an interface, use the following command:
```sh
Router(config-int)# ip access-group list-number {in|out|both}
```

***Remember that the ACL should be defined PRIOR to applying to an interface.***

***ACL's can be applied to any routed interface.***  

On Routers, they can be applied to **regular interfaces** or **sub-interfaces**. On multi-layer switches, ACL's can be applied to a **routed port** or **SVI's** as well.  

When applying an ACL to an SVI, remember to imagine the SVI as if it were a physical port on the "router".  Therefore, applying an ACL inbound to an SVI means it will ***apply to traffic coming from the SVI's VLAN and outbound would apply to traffic destined to the SVI's LAN***.

#### Best Practices
* Standard ACL's should be applied **closest** to the destination.  
  
  This is due to the fact that they only match on the source address, so applying them close to the source would likely block more traffic than desired.  

* Extended ACL's are recommended to be applied closest to the source, due to the fact that rules can be made more granular and are less likely to block traffic unintentionally.  

* Applying Extended ACL's closer to the source saves network resources by preventing traffic that will eventually be blocked from traveling too far across the network.  

***However, as with all best practices, you should consider your situation and decide where to best apply ACL's.***

### Applying ACL’s to SSH
ACL's can also be applied to the `VTY` line to restrict `SSH` access.  A standard ACL is usually the best method to use here, as you are only concerned about the source IP.  To apply a numbered ACL to the VTY line, use the following command:
```sh
Router(config-int)# access-class list-number {in|out}
```

Naturally, you would want to use 'in' for inbound, since we are concerned with incoming connections to the VTY line.
T
o apply a named ACL to a VTY line, use this command instead:
```sh
Router(config-int)# ip access-class list-name {in|out}
```

### Verification &Troubleshooting
To view all created ACLs on the device, along with the ACE line numbers, use the following command:
```sh
Router# show ip access-list
```

This command will show a specific ACL, but without the line numbers:
```sh
Router# show ip access-list {acl-number|acl-name}
```

***With either show command, as an ACL receives matches, a number will appear in parenthesis beside the ACE's, showing the number of times that ACE has received a match.***  

**This number is not 100% reliable** and sometimes is slow to update.  You may need to rerun the show command several times before seeing a match.
