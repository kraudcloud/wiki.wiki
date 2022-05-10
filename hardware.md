Containers are scheduled on available hardware automatically.
Specific constraints, such as a host device, will reduce the set of available nodes.



the physical node classes are as follows:

| node class name     | cpu                      | mem       | local NVME   | special features |
|---------------------|--------------------------|-----------|--------------|------------------|
| main                | ~32 core AMD EPYC        | 512GB ECC | KIOXIA CD6-R | AMD SEV          |
| nuc (intel nuc)     | quad core pentium silver | 8GB       | none         | Intel SGX2 |
| pi4 (rpi cm4)       | quad core A72            | 8GB       | 1TB ssd      |    |