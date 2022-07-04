
pods are started as microvm, fully isolated from the physical machines.
customers do not share a kernel and container escape vulnerabilities do not affect pods on kraud.

every pod is connected to every other pod with a virtual mesh network.
customer networks (vpcs) are virtually isolated with VXLANs.

```yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: echo3
  labels:
    app:  echo
    text: world
spec:
  containers:
  - name:   echo
    image:  hashicorp/http-echo
    args: ["-text=\"hello from pod3\""]

```