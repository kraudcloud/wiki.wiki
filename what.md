# kraud is bringing the cloud home

we're offering managed kubernetes for insanely low prices, in Europe.
this is possible by.. not actually using kubernetes.

We just fake the api for your convenience. Your pods are completely isolated, because they're actually implemented as micro-vms with an AMD SEV hypervisor barrier on an HPC cluster.
 
Your network is also entirely private using wireguard to protect against physical intrusion.

The control plane is a proprietary multi-tenancy distributed machine somewhat inspired by the original google borg.

This may lead to a bumpy experience in early stages where we're not done emulating all of the k8s apis,
but in turn has the advantage that we also emulate other apis for the same virtual cluster, such as docker swarm.
You can use all of these tools with the same cluster.

Clusters can be as small as 1GB of memory, with the control plane not using any of that. 
The theoretical cluster size limit is 100 Petabyte of main memory, but in practice we currently can't offer more than 1TB due to hardware cost.

