
```yaml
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
    image:  hashicorp/http-echo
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
    image:  hashicorp/http-echo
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
    image:  hashicorp/http-echo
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
    - protocol:   tcp
      port:       80
      targetPort: 5678
---
apiVersion: v1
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