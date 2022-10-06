images are stored directly in kraud object storage instead of being pulled on each pod start

by default, images are pulled from [dockerhub](https://hub.docker.com/).

you can copy any image you built locally to the cloud using this command:

```sh
docker save myimage | docker -c kraud.user load
```