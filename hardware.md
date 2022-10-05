Containers are scheduled on available hardware automatically.
Specific constraints, such as a host device, will reduce the set of available nodes.



the physical node classes are as follows:

| node class name     | typical cpu              | mem       | ephemeral volume  | special features |
|---------------------|--------------------------|-----------|--------------|------------------|
| main                | ~32 core AMD EPYC        | 1TB ECC   | very fast NVME (KIOXIA CD6-R) |        |
| milan               | ~32 core AMD EPYC MILAN  | 1TB ECC   | very fast NVME (SAMSUNG) |  SEV-SNP     |
| pi4 (rpi cm4)       | quad core A72            | 8GB       | slow  NVME      |    |