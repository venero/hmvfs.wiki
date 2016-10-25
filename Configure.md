# Configure

## How to mount HMVFS
1. Add `memmap=2G\$40M` to the kernel boot parameters, 2G & 40M represents reserved size and start address respectively.

2. Use command like `mount -t pmfs -o physaddr=0x100000000,init=40M none ~/mfs` to mount HMVFS.

## Arguments of grub for starting kernel
Adding 'memmap=2G$4G' to the kernel boot parameters will reserve 2G of memory, starting at 4G. (You may have to escape the $ so it isn't interpreted by GRUB 2, if you use that as your boot loader.)

Checkout [how to configure PMFS](https://github.com/linux-pmfs/pmfs#configuring-pmfs) for further information.

## Definiton of access, change and modify time in HMFS
- access (`__le64 i_atime`): read or write file
- modify (`__le64 i_mtime`): contents of file change
- change (`__le64 i_ctime`): status of file change, such as ino, i_size, etc

