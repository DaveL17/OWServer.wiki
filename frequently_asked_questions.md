***What's with the Auto Detect Servers feature?  It doesn't seem to be working 
for me.***  
  The auto detection feature works best when the EDS server and Indigo are on 
the same network.  If they are on separate subnets, they will need to be able 
to communicate with each other.

  It's also been discovered that the feature may not work over a VPN. This might 
occur (for instance) if the EDS server is at another location.  It is likely, (but 
untested) that it would work if the EDS server has a static IP address that is 
reachable from the Internet. 
