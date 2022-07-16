#  2022 07 16

## assigned ingress domain is now routable

users can now use their designated ingress domain directly in Ingress objects in addition to any custom domain they have.
This lets you experiment with kraud without bringing your own domain.

the quickstart has been changed accordingly

```diff
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: echo
spec:
  rules:
-  - host: google.com
-    http
+  - http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: echo
            port:
              number: 80

```
