## Trunk Troubleshooting
If a trunk port is not working, check the following
* Is one of the ends of the link shutdown?
* Are both ends configured as trunk ports?
* Do both ends have matching Native VLANs?

## VLAN Troubleshooting
Anytime a VLAN isn't working, it's best to troubleshoot it at layers.  
* Begin with Layer 2, check and make sure the VLAN exists in the local switch's VLAN database
* Make sure the VLAN is assigned to the correct port
* If all the layer 2 information checks out, begin looking at the layer 3 setup.  
* Make sure the SVI's are up by checking the brief routed interface listing.  
* Make sure IP routing is enabled as well.
