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
  tls:
   - hosts:
      - echo.example.0x.pt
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


## docker


docker does not have ingresses or services, so we generate them from tags.
the syntax is kr.ingress.{container-port}=https://{domain}/{path}

```sh
docker run -ti --label kr.ingress.80='https://nginx.example.com' nginx
```

this equally works with compose/swarm services



## adding a custom domain

as we're currently in an early stage, manual verification is required to use a custom domain with a kraud ingress. please contact [support@kraud.cloud](mailto:support@kraud.cloud)

the ingress domain and its available CNAME domains are returned in the TLS field of the ingress object.

```
$ kubectl describe ingress default

Name:             default
Namespace:        default
Address:          962pggx8.1d.pt
Default backend:  
TLS:
  SNI routes echo.example.0x.pt
[...]

```

with an example subdomain "mypage.example.com"

- if your ingress is "962pggx8.1d.pt"
- then add a CNAME record "mypage" to your "example.com" domain
- with the content being "962pggx8.1d.pt."

with an example domain "example.com"

- if your ingress is "962pggx8.1d.pt"
- then add an ALIAS record "mypage" to your "example.com" domain
- with the content being "962pggx8.1d.pt."

don't hesitate to contact support if you need help setting up your ingress




