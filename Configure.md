# Configure

## Kernel version
Linux 3.11.0 is the first choice ~~since [PMFS](https://github.com/linux-pmfs/pmfs) is build on this verion~~.

There will be changes in code required for mounting HMVFS in other versions of Linux kernel.

For example, in Linux 3.10, a symbolic link function is not supported.

## NVM support
To ensure consistency, we expect NVM to be attached to __memory bus__ rather than PCI bus,
also NVM should support at least __8 bytes atomic write__. 
Then we can access data in NVM directly via __LOAD/STORE__ instructions of CPU(x86_64).

Like other in-memory storage systems, HMVFS uses CPU primitives `mfence` and `clflush` to guarantee the durability of metadata. 
In system's startup, we use `ioremap_nocache`(a function provided by Linux kernel) to mark the memory region as uncacheable.

## How to mount HMVFS
1. Add `memmap=2G\$4G` to the kernel boot parameters, 2G & 4G represents reserved size and start address respectively.
It is highly recommended to configure [Ramdisk](https://github.com/venero/hmfs/wiki/Evaluation#setup-through-make-install)
simultaneously.

2. Use command like 
```
sudo mount -t hmfs -o physaddr=0x100000000,init=2G,gid=1000,uid=1000 none ~/mnt-hmfs
```
to mount HMVFS.

## How to find usable in-memory address space

Check the beginning of `dmesg` for:
```
[    0.000000] e820: BIOS-provided physical RAM map:
```
Lookup space in `usable` to map, not `reserved`

## Arguments of grub for starting kernel
Adding 'memmap=2G$4G' to the kernel boot parameters will reserve 2G of memory, starting at 4G. (You may have to escape the $ so it isn't interpreted by GRUB 2, if you use that as your boot loader.)

Checkout [how to configure PMFS](https://github.com/linux-pmfs/pmfs#configuring-pmfs) for further information.

## Common errors and how to solve them

### Regarding `error: ‘HMFS_SUPER_MAGIC’ undeclared`
Please add 
```
#define HMFS_SUPER_MAGIC        0xABBF
```
to
```
/lib/modules/`uname -r`/build/include/uapi/linux/magic.h
```

### Regarding `include/linux/compiler-gcc.h:103:30: fatal error: linux/compiler-gcc5.h: No such file or directory`

It happens when mounting HMFS on Centos servers with high version.

Please copy
```
/usr/src/kernels/`uname -r`/include/linux/compiler-gcc4.h
```
to
```
hmfs/include/linux/compiler-gcc5.h
```