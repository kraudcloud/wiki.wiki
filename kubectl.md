# using kubectl with kraud

1. obtain and extract k8.zip for your account

```sh
unzip account.zip
kubectl config set-cluster kraud \
    --embed-certs \
    --server=https://uid.u.kraudcloud.com \
    --certificate-authority=account/ca.crt \
    --client-certificate=account/client.crt \
    --client-key=account/client.key
rm -r account account.zip
```