images are stored directly in kraud object storage instead of being pulled on each pod start

in order to start a pod with an image, you currently need to pull it explicitly.
the default registry is hub.docker.com.


```yaml
---
apiVersion: v1
kind: Image
metadata:
  name: busybox
spec:
  ref: busybox

```