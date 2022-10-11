## k8s

ingress is fully managed on kraud. you simply deploy Ingress objects in k8s.
Only host based rules are evaluated. defaultBackend is only evaluated on dedicated ingress instances.

TLS Certificates will be requested for you from an ACME provider such as letsencrypt, for free.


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


docker does not have ingresses or services, so we generate them from tags on the ingress named "default" in the "default" namespace.
the syntax is kr.ingress.{container-port}=https://{domain}/{path}

```sh
docker run -ti --label kr.ingress.80='https://nginx.example.com' nginx
```

this equally works with compose/swarm services

## default ingress


to use a subdomain of your default assigned ingress domain, use sub.* , i.e. 


```sh
docker run -ti --label kr.ingress.80='https://wiki.*' nginx
```

will assign wiki.asd123.1d.pt




## adding a custom domain to an ingress

A domain must be bound to an ingress before it is routed and it can only be bound to one ingress.
To bind a domain, put it into a tls field in ingress

```yaml
---
apiVersion: v1
kind: Ingress
metadata:
  name: default
spec:
  tls:
   - hosts:
      - echo.example.0x.pt
```

as we're currently in an early stage, manual verification may be required. please contact [support@kraud.cloud](mailto:support@kraud.cloud) if the api server rejects the field

the public reachable ip addresses of your ingress are returned in "address".
unless it's a dedicated ingress, you must not directly use the ip as A records. Instead use CNAME and ALIAS to direct your domain to the ingress.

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

## custom and default wildcard domains

adding a wildcard domain such as  "*.example.com" allows routing in kraud ingress based on any subdomain of that wildcard.

for example this default ingress has a default kraud 1d.pt as well as a custom example.com wildcard

```
$ kubectl describe ingress default
TLS:
  SNI routes *.da1g81c9.1d.pt , *.example.com
[...]
```

a host rule may then pick any subdomain

```yaml
  rules:
  - host: echo.example.com
    http:
```


