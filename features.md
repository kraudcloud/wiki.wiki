### do services and inter-pod networking work

yes, networking is feature complete. but expect bugs.

### does helm work yet?

sort of. with a very limited amount of charts since RBAC and app/v1 arent yet ready.
this is actively worked on.

### does portainer work yet?

no. 

### do sidecars work yet?

sort of. we're not sure what sidecars actually make sense and need user feedback first.

### does persistence work?

yes, but only ReadWriteOnce is available so far

### does ingress work?

yes, but the domains need to be approved manually by kraud staff

### can i use any container image?

no, currently only public images from dockerhub work

### kubernetes / kubectl objects


| resource name          | stage       | documentation  |
|------------------------|-------------|----------------|
| Pod                    |  available  | [wiki/pods](https://github.com/kraudcloud/wiki/wiki/pods)  |
| Image                  |  available  | [wiki/images](https://github.com/kraudcloud/wiki/wiki/images)  |
| Ingress                |  available  | [wiki/ingress](https://github.com/kraudcloud/wiki/wiki/ingress)  |
| Service                |  available  |   |
| PersistentVolumeClaim  |  available  |   [wiki/volumes](https://github.com/kraudcloud/wiki/wiki/volumes) |
| Volume                 |  planned    |   [wiki/volumes](https://github.com/kraudcloud/wiki/wiki/volumes) |
| Deployment             |  planned    |    |
| ReplicaSet             |  planned    |    | 
| CronJob                |  planned    |    | 

