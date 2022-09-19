# Commands
### Enable mode then Config term access
```
Switch> enable
Switch# conf t
```
Ending prompt:
```
Switch(config)#
```

### Set switch hostname
```
Switch(config)#  hostname <hostname>
```

### Setup RIP dynamic routing
```
enable
conf term
router rip
version 2
network <ipaddress> (or <networkID>)
no auto-summary
```
### Show RIP configuration
```
show ip route
```
or
```
show ip rip database
```