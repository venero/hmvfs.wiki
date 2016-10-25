# Configuring HMVFS
## 1. How to mount HMVFS
1.1. add `memmap=2G\$40M` to the kernel boot parameters, 2G & 40M represents reserved size and start address respectively

1.2. use command like `mount -t pmfs -o physaddr=0x100000000,init=40M none ~/mfs` to mount HMVFS