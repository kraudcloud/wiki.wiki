## available options

persistence is available as volumes,
there are currently 3 types of volumes:


#### 1. shared file system

File volumes behave like docker volumes and are fully managed for you including redundancy and backups. They can be accessed by multiple pods simultaneously and support concurrent read/writes to some degree. This is useful for configs and other shared data that doesn't have high performance requirements. Since the intent is to emulate docker volume behavior, this is the default choice if you don't know which volume type you need. 

File volumes have infinite size and require no upfront commitment. Only storage in actual use will count towards your plans limit.

#### 2. block storage

Block storage is network attached SSD from a ceph cluster. It has redundant and has much better performance than file volumes.
Usually it will be automatically formated and mounted as ext4 but can also be used as raw block device available in /dev/volumes/ by not specifying any volumeMounts.  Note that block storage cannot migrate between datacenter segments. It can only be used by pods within the same segments.

block storage is pre-allocated and immediately counts towards your plans storage limit when allocated.
It can be scaled up at any time by re-applying the object with a larger size. To reduce the size of a volume you must delete and recreate it.



#### 3. ephemeral nvme

The fastest option is a pcie attached local nvme. There is no redundancy and all data will be lost on pod restart or migration.
This is useful for caches which require very high write performance. 


## requesting a volume using k8s

to request a block volume from kraud, use a PersistentVolumeClaim

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 300Gi
  storageClassName: block
---
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - name:  postgres
    image: postgres
    volumeMounts:
    - mountPath: /var/lib/postgresql/data
      name: postgres
  volumes:
  - name: postgres
    persistentVolumeClaim:
      claimName: postgres
```


the placer will launch the pod in the same segment as the volume automatically.


examples of other claims:

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cache
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: ephemeral
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: www_public
spec:
  accessModes:
    - ReadWriteMany
  resources:
    limits:
      storage: 1000Gi
  storageClassName: fs
---
