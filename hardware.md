Containers are scheduled on available hardware automatically.
Specific constraints, such as a host device, will reduce the set of available nodes.



the physical node classes are as follows:

| node class name     | typical cpu              | mem       | local  cache  | special features |
|---------------------|--------------------------|-----------|--------------|------------------|
| main                | ~32 core AMD EPYC        | 512GB ECC | extremely fast NVME (KIOXIA CD6-R) |         |
| nuc (intel nuc)     | quad core pentium silver | 8GB       | slow  ssd             | Intel SGX2 |
| pi4 (rpi cm4)       | quad core A72            | 8GB       | slow  NVME      |    |