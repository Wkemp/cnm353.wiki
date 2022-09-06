### enable mode config term access

```
enable
conf term
```
### set hostname
```
enable
conf term
hostname <hostname>
```
### set no domain-lookup for typos
```
enable
conf term
no ip domain-lookup
```
### configure interface
```
enable
conf term
int Gi0/0
ip address <ipaddress> <subnetmask>
```
### enable interface
```
enable
conf term
int Gi0/0
no sh
```

Section 4: VLAN Tagging with Routers
When connecting a trunk port to a standard router port, the router can have multiple logical interfaces on the same physical port.  This is accomplished by creating numbered sub-interfaces for the connected port and tagging packets with the VLAN ID of the VLAN(s) being trunked to the router's port.  By doing this, multiple networks can be connected and routed with a single router port.  This type of setup is known as a 'router on a stick' because the router logically connects the segmented VLAN's but is only physically connected by one port.
NOTE:  It’s not required that the sub-interface number match the VLAN ID, but it is best practice. 
NOTE2:  If the parent interface is shut down, all sub-interfaces will be shut down as well.
```
Router(config)# interface <interface_name>
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface <interface_name>.<subinterface_number>
Router(config-subif)# encapsulation dot1q <vlan_number>
Router(config-subif)# ip address <ip> <subnet_mask>
```

### check conf of interfaces
```
enable
conf term
show ip int brief
```

