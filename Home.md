# Welcome to the HMVFS wiki!

## What is HMVFS?
HMVFS (Hybrid Memory Versioning File System) is a log-structured versioning in-memory file 
system based on the hybrid memory of DRAM and NVM.

## For the integration of the 863-project

I recommend using [release 0.5](https://github.com/venero/hmfs/releases/tag/v0.5) as the final version of HMFS.

## Why private repository?
HMVFS is a part of the on-going 863-project of in-memory computing. 

Many papers, patents and software copyrights are related to it.

~~Therefore, **this repository will remain private until the project conclusion completes**.~~

This repository is **public** now.

## Design goals
- Strong consistency
    - A [Stratified File System Tree (SFST)](https://github.com/venero/hmfs/wiki/Structure#stratified-file-system-tree-sfst) represents the snapshot of whole file system
    - Atomic snapshotting is ensured
- Fast recovery
    - Almost no redo or undo overhead in [recovery](https://github.com/venero/hmfs/wiki/Versioning#crash-recovery)
- High performance
    - Utilize the byte-addressability of NVM to update the tree metadata at the granularity of bytes
    - Log-structured updates to files balance the endurance of NVM
    - Avoid write amplification
- User friendly
    - Snapshots are created automatically and transparently

## Features
- NVM-friendly
- Space-efficient file system snapshotting
- Decouples tree metadata from tree data
- High performance and consistency guarantee
- POSIX compliant

## Papers
__HMVFS: A Hybrid Memory Versioning File System__ [(PDF version)](http://ieeexplore.ieee.org/document/7897079/)

_Shengan Zheng, Linpeng Huang, Hao Liu, Linzhu Wu, Jin Zha_

Published in MSST 2016

__A Consistency Mechanism for NVM-Based in-Memory File Systems__ [(PDF version)](http://dl.acm.org/citation.cfm?id=2903160)

_Jin Zha, Linpeng Huang, Shengan Zheng, Linzhu Wu and Hao Liu_

Published in CF 2016

__A Survey to Structure of Directories in File System__ [(PDF version)](https://link.springer.com/chapter/10.1007/978-981-10-3770-2_9)

_Linzhu Wu and Linpeng Huang_

Published in ICCCCS 2016

__HMVFS: A Versioning File System on DRAM/NVM Hybrid Memory__ [(PDF version)](https://www.sciencedirect.com/science/article/pii/S074373151730299X)

_Shengan Zheng, Hao Liu, Linpeng Huang, Yanyan Shen and Yanmin Zhu_

Published in JPDC 2017

__Adaptive Prefetching for Accelerating Read and Write in NVM-Based File Systems__ [(PDF version)](http://ieeexplore.ieee.org/document/8119190/)

_Shengan Zheng, Hong Mei, Linpeng Huang, Yanyan Shen and Yanmin Zhu_

Published in ICCD 2017

__A DAX-enabled mmap mechanism for log-structured in-memory file systems__ [(PDF version)](http://ieeexplore.ieee.org/abstract/document/8280456/)

_Zhixiang Mao, Shengan Zheng, Linpeng Huang and Yanyan Shen_

Published in IPCCC 2017

__HMFS: A hybrid in-memory file system with version consistency__ [(PDF version)](https://www.sciencedirect.com/science/article/pii/S0743731518300662)

_Hao Liu, Linpeng Huang, Yanmin Zhu, Shengan Zheng and Yanyan Shen_

Published in JPDC 2018
