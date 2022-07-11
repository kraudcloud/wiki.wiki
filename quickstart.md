
to deploy pods on the cluster, you will need to install kubectl from the official kubernetes tools
https://kubernetes.io/docs/tasks/tools/

An authentication package will be provided to you to access the control plane.

Helm doesn't really work yet, so deployment will involve writing kubernetes objects manually, usually in yaml.

for example this stack is life at https://echo.example.0x.pt/


```yaml
---
apiVersion: v1
kind: Image
metadata:
  name: ubuntu
spec:
  ref: ubuntu
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-rbd
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100G
  storageClassName: rbd
---

apiVersion: v1
kind: Pod
metadata:
  name: ubuntu
spec:
  containers:
  - name:  ubuntu
    image: ubuntu
    volumeMounts:
    - mountPath: /data/
      name: demo-rbd-vol
  volumes:
  - name: demo-rbd-vol
    persistentVolumeClaim:
      claimName: demo-rbd
---
apiVersion: v1
kind: Image
metadata:
  name: busybox
spec:
  ref: busybox
---
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  annotations:
    kraud.cloud/mem: 1G
spec:
  containers:
  - name:  busybox
    image: busybox
---
apiVersion: v1
kind: Image
metadata:
  name: hashicorp-http-echo
spec:
  ref: hashicorp/http-echo
---
apiVersion: v1
kind: Pod
metadata:
  name: echo1
  labels:
    app:  echo
    text: hello
spec:
  containers:
  - name:   echo
    image:  hashicorp-http-echo
    args: ["-text=\"hello from pod1\""]
---
apiVersion: v1
kind: Pod
metadata:
  name: echo2
  labels:
    app:  echo
    text: world
spec:
  containers:
  - name:   echo
    image:  hashicorp-http-echo
    args: ["-text=\"hello from pod2\""]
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
    image:  hashicorp-http-echo
    args: ["-text=\"hello from pod3\""]
---
apiVersion: v1
kind: Service
metadata:
  name: echo
spec:
  selector:
    app: echo
  ports:
    - protocol:   TCP
      port:       80
      targetPort: 5678
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: echo
spec:
  rules:
  - host: echo.example.0x.pt
    http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: echo
            port:
              number: 80
---

```