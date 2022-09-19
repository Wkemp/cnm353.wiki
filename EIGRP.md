# Overview
Enhanced Interior Gateway Routing Protocol, or EIGRP, is an advanced distance-vector routing protocol, meaning it uses algorithms that factor in the distance between nodes as well as the bandwidth of the links and other factors to compute the best possible routes on a network.  

# Configuration
In order to configure a simple EIGRP router, EIGRP, the following must be configured:
* EIGRP must be enabled on the router
* Auto-summary should be disabled
* You must specify the Network ID and WILDCARD masks of the connected networks you wish to advertise
* You must also specify the Network ID and WILDCARD masks of the links over which you want to advertise routes
#### Notes
* Notice that unlike RIP, EIGRP requires the full network ID and mask because EIGRP supports classless routing.
* EIGRP uses the wildcard mask, not the subnet mask.  Remember that the wildcard mask is basically the opposite of a subnet mask.  You can imagine it is the difference in subtracting the subnet mask from 255.255.255.255.  
  For example, the subnet mask `255.255.240.0` would produce the wildcard mask `0.0.15.255`.  ***Always remember, you must use the wildcard mask.**

## Configuration Commands
To configure EIGRP, use the following commands:
```sh
Router(config)# router eigrp <AS_ID>
Router(config-router)# no auto-summary
Router(config-router)# network <network_ID> <wildcard_mask>
```

***Remember that EIGRP must be configured on all routers that will be connected using EIGRP.***

Note that the `AS_ID` is the **Autonomous System ID**, a number chosen by the user, but it needs to match on all the EIGRP devices that will be connected together.

## Verification & Troubleshooting
In order to properly diagnose EIGRP, you will need to verify a few things.

### Neighbor Relationships
The first thing to check is the neighbor relationships, which shows the other routers your device has formed an adjacency with (which means they have successfully connected using the routing protocol).
Use the following command to  check neighbor relationships:
```sh 
Router# show ip eigrp neighbors
```
When a neighbor is connected, the IP address will be shown along with the local interface it is connected to as well as other info.  

If nothing shows up in the neighbors list, then try pinging the neighboring device to make sure there is L3 connectivity.  If you can ping it, then verify that EIGRP is configured with the network assigned to the link between the two devices.

### Topology Table
The second thing to check is the topology table.  This table shows the networks known by the EIGRP process.  At minimum, this table should show the networks connected to the router itself, assuming they are supposed to be advertised.  

Use this command to view the topology table:
```sh
Router# show ip eigrp topology
```
Running this command will show some information about the networks known to EIGRP.  If nothing is in this table, verify that EIGRP is configured with these networks and that the interfaces themselves are up.  Connected networks are show along with their interface, learned networks are shown along with the IP of the router they learned the network from.

### EIGRP Control Traffic
This last command is a little less specific but can give you some general information about the EGRIP packets being sent and received by the system.  

This command is shown below:
```sh
Router# show ip eigrp traffic
```

This command will show the management traffic sent to and from neighboring devices.  If you are only seeing sent items and nothing being received, check your neighbor relationships and your links to the other devices.

# Securing EIGRP
While the above configuration allows you EIGRP to function, it is not secure.  Anyone could connect a router to the network using the same Autonomous System and inject their own malicious routes into the network.

However, this can be avoided by requiring authentication for EIGRP.

## Configure EIGRP Authentication
To configure EIGRP authentication, the keys used in the authentication process have to be configured and attached to an interface along with specifying a mode of authentication (MD5 in this case). ***Any interface that has authentication configured on it will not form neighbor relationships through that interface unless the neighbor passes the authentication process.***

The configuration of EIGRP message authentication is carried out in two steps:
1. The creation of a keychain and key
   * The name of the keychain is user-defined.
   * Each key created within the keychain is then given a number and key-string, which is the password that will be require for authentication by neighboring devices.
2. Configuring individual interfaces to require authentication for EIGRP based on the created keychain

### Configure the Keychain
To configure the keychain, the commands below are used:
```sh
Router(config)# key chain <keychain_name>
Router(config-keychain)# key <key_number>
Router(config-keychain-key)# key-string <password>
```
***Remember***

* These keys and keychains will need to be made on every router participating in EIGRP.
### Assign Keychain to interface(s)
Once the keychain and key are created, the key associated with the keychain can now be assigned to individual interfaces to be used for authentication with EIGRP using the following commands:
```sh
Router(config-int)# ip authentication key-chain eigrp <AS_ID> <keychain_name>
Router(config-int)# ip authentication mode eigrp <AS_ID> md5
```
***Remember*** 

+ The authentication configuration must be configured on each interface that will have an EIGRP neighbor connected to it.  
+ The interface range command is useful here to apply these commands to multiple interfaces at once.
+ Once the keychains and authentication commands are applied to all EIGRP routers, check the neighbor relationship table to make sure the routers all formed adjacencies.
