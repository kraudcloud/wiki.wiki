## Current expected stability of production system

kraud is production ready for early adopters.
in 2020-2021 we had a total of 1 hour downtime.

interfaces and apis are subject to change as we learn about customer needs.

continuity features:

- [x] survives power failure with redundant A/B power with backup
- [ ] survives network failure with redundant control plane network
- [x] survives disk failure with 10TB SSD ceph cluster
- [x] survives compute node failure with hashicorp cluster
- [ ] survices building fire with replication zones

