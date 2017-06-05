# Evaluation
We use [filebench](https://github.com/filebench/filebench) as our first benchmark
## Filebench
1. Pre-install
```
sudo apt-get install intltool automake libtool flex bison
```
Or checkout: [http://www.linuxidc.com/Linux/2011-03/32842.htm](http://www.linuxidc.com/Linux/2011-03/32842.htm)

2. Download

Download from [https://github.com/filebench/filebench/releases](https://github.com/filebench/filebench/releases)

3. Install

Follow the install guide [here](https://github.com/filebench/filebench)

4. Run

Type `filebench` in **Terminal**

# How to mount other file systems

Currently, we use several file system bellow as the comparisons to HMFS.

[PMFS](#pmfs), [EXT4](#ext4), [BTRFS](#btrfs), [NILFS2](#nilfs2), [NOVA](#nova)

[Ramdisk](#ramdisk) is used to run the traditional disk-based file systems.

Assume `ram*` is a configured ramdisk.

Mount point is set to `~/benchdir` by:
```
benchdir="/home/venero/benchdir"
mkdir -p ${benchdir}
```
## PMFS

The source code of PMFS is at github. 
([https://github.com/linux-pmfs/pmfs](https://github.com/linux-pmfs/pmfs))

To download the source code:

```
git clone https://github.com/linux-pmfs/pmfs.git
```

To compile the kernel:
```
make menuconfig
```
Enter `File systems` -> `Miscellaneous filesystems` -> `Persistent and Protected PM file system support`

Select all entries it provides

Then
```
make
make modules_install
make install
```

To mount PMFS:
```
mkdir -p ${benchdir}/mnt-pmfs
sudo mount -t pmfs -o physaddr=0x100000000,init=2G none ${benchdir}/mnt-pmfs
df -ahT | grep ${benchdir}
```
To unmount PMFS:
```
sudo umount ${benchdir}/mnt-pmfs
```

## EXT4

EXT4 has been integrated into the linux kernel. 

To mount EXT4:

```
sudo mkfs.ext4 /dev/ram0
mkdir -p ${benchdir}/mnt-ext4
sudo mount /dev/ram0 ${benchdir}/mnt-ext4
df -ahT | grep ${benchdir}
```
To unmount EXT4:

```
sudo umount ${benchdir}/mnt-ext4
```
## BTRFS

BTRFS has been integrated into the linux kernel as a module. 

Pre-mount:
```
sudo apt-get install btrfs-tools
```

To mount BTRFS:

```
sudo mkfs.btrfs /dev/ram0
mkdir -p ${benchdir}/mnt-btrfs
sudo mount /dev/ram0 ${benchdir}/mnt-btrfs
df -ahT | grep ${benchdir}
sudo btrfs subvolume create ${benchdir}/mnt-btrfs/new_sub
```
The last step is creating a sub-volume, since BTRFS only operates on sub-volumes.

To unmount BTRFS:

```
sudo umount ${benchdir}/mnt-btrfs
```

## NILFS2

NILFS2 has been integrated into the linux kernel as a module. 

Pre-mount:
```
sudo apt-get install nilfs-tools
```

To mount NILFS2:
```
sudo mkfs.nilfs2 /dev/ram0
mkdir -p ${benchdir}/mnt-nilfs2
sudo mount -t nilfs2 /dev/ram0 ${benchdir}/mnt-nilfs2
df -ahT | grep ${benchdir}
```

To unmount NILFS2:

```
sudo umount ${benchdir}/mnt-nilfs2
```

## NOVA

Follow the instructions on [https://github.com/NVSL/NOVA](https://github.com/NVSL/NOVA) with Linux 4.3 or above.

## Ramdisk

### Setup through `make install`

1. Enter linux kernel source code directory

2. `make menuconfig`

3. Enter `Device Drivers` -> `Block devices`

4. Set `Default number of RAM disks` to `2`

5. Set `Default RAM disk size (kbytes)` to `1048576`

6. Save the configuration and make.

### Setup through `grub`

Add `ramdisk_size=1048576` after `linux   /boot/vmlinuz-3.11.0+`

