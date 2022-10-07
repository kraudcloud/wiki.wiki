## 07.10.2022 user wildcard domains are now available

users can now bring custom wildcard domains and generate specific subdomains on the fly using any kraud ingress api.

see https://github.com/kraudcloud/wiki/wiki/ingress#custom-and-default-wildcard-domains


## 16.07.2022 assigned ingress domain is now routable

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
-  - host: echo.example.0x.pt
-    http
+  - http:
      paths:
      - pathType: Prefix
-        path: "/"
+        path: "/echo"
        backend:
          service:
            name: echo
            port:
              number: 80

```

which makes it reachable at https://96jpgtx8.1d.pt/echo
