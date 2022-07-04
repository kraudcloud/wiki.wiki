## k8s

ingress is fully managed on kraud. you simply deploy Ingress objects in k8s.
Ingresses must use a host based rule, there is no default route.

A TLS Certificate will be requested for you from an ACME provider such as letsencrypt, for free.


```yaml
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

```


## adding a domain

as we're currently in an early stage, manual verification is required to use a custom domain with a kraud ingress. please contact [support@kraud.cloud](mailto:support@kraud.cloud)

after having received your ingress domain, please configure your domain to point at the ingress with a CNAME or ALIAS.

for example

if your ingress is "u8asnd.1d.pt"
and your domain is "mypage.example.com"
then add a CNAME record "mypage" to your "example.com" domain
with the content being "u8asnd.1d.pt."
for example

if your ingress is "u8asnd.1d.pt"
and your domain is "example.com"
then add an ALIAS record "mypage" to your "example.com" domain
with the content being "u8asnd.1d.pt"
don't hesitate to contact support if you need help setting up your ingress




