# How to study HMVFS?

If you are a new Ph.D. or master student in DDST who wants to study HMVFS for research, paperwork or just for fun, I suggest you follow the steps below:

1. [In-memory file systems](#in-memory-file-systems)

2. [F2FS](#f2fs)

3. [Blog](#blog)

4. [Papers](#papers)

5. [Code](#code)

## In-memory file systems
Traditional in-memory file systems: 
[PMFS](http://dl.acm.org/citation.cfm?id=2592814),
[BPFS](http://dl.acm.org/citation.cfm?id=1629589),
[SCMFS](http://dl.acm.org/citation.cfm?id=2063436).

Modern in-memory file systems: 
[NOVA](https://www.usenix.org/system/files/conference/fast16/fast16-papers-xu.pdf),
[HiNFS](http://dl.acm.org/citation.cfm?id=2901324),
[SIMFS](http://ieeexplore.ieee.org/abstract/document/7377090/).

Traditional in-memory file systems focus on the functionality of NVM-based file system, while modern ones focus on performance.

## F2FS
Materials including 
[paper](https://www.usenix.org/system/files/conference/fast15/fast15-paper-lee.pdf), 
[video](https://www.usenix.org/conference/fast15/technical-sessions/presentation/lee),
[wiki](https://en.wikipedia.org/wiki/F2FS),
[Kernel document](https://www.kernel.org/doc/Documentation/filesystems/f2fs.txt)

## Blog
Check out [these blogs](http://my.csdn.net/sunwukong54) from Linzhu Wu,
which include fruitful insights on F2FS and HMVFS.

## Papers
Published papers are listed [here](https://github.com/venero/hmfs/wiki#papers), the list will keep updating.

## Code
V0.4 or earlier version: [repo of Hao Liu](https://github.com/timemath/hmfs)

V0.5 or earlier version: [repo of Linzhu Wu](https://github.com/wulinzhu/hmfs)

Current version: [repo of Shengan Zheng](https://github.com/venero/hmfs) 

### Possible routine of code reading:

A. Follow the trace of file open, read, write, sync.

B. super.c

C. node.c segment.c file.c

D. data.c inode.c

E. checkpoint.c

F. dir.c gc.c namei.c

G. hash.c symlink.c xattr.c util.c

