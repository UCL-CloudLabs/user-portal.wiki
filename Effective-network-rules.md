A simple way of checking whether or why traffic is allowed to an Azure VM is to use a [Network Watcher](https://docs.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem). This will let you specify incoming/outgoing IPs and ports to check, and will return:
- the result (i.e. whether traffic is allowed or blocked), and
- an explanation of why (i.e. which rule caused it).

The linked documentation page has examples of how to interpret the results by examining the existing rules more closely.

Note that this will give information about what traffic is allowed through Azure. It may be that the VM itself has a firewall or additional constraints, which could be configured through e.g. `iptables`. The [info for the FPR calculator sample site](https://github.com/UCL-CloudLabs/docker-sample/tree/fpr-calculator) has examples of how to set this up.