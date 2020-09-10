# How to study DPFS?

If you are a new Ph.D. or master student in DDST who wants to follow our ongoing project DPFS, I suggest you follow the steps below:

1. [Linux Kernel Architecture](#linux-kernel-architecture)

2. [Persistent memory](#persistent-memory)

3. [Basic concepts of persistent memory based file systems](#basic-concepts-of-persistent-memory-based-file-systems)

4. [Persistent memory based file systems](#persistent-memory-based-file-systems)

5. [Basic concepts of distributed persistent memory based file systems](#basic-concepts-of-distributed-persistent-memory-based-file-systems)

6. [Distributed persistent memory based file systems](#distributed-persistent-memory-based-file-systems)

7. [Coding](#coding)

## Linux Kernel Architecture

[《深入Linux内核架构》](https://item.jd.com/10064468.html)
(a.k.a. _The big red book_)

Read Chapter 1, 2, 3, 8 and 9.

Goal: Understand the basic concepts of Linux and file systems

_Estimated Reading Time: 1 month_

## Persistent memory

Do some research on persistent memory.

You may start with:

[Programming Models for Emerging Non-Volatile Memory Technologies](https://www.usenix.org/system/files/login/articles/08_rudoff_040-045_final.pdf)

[Persistent Memory Programming](https://www.usenix.org/system/files/login/articles/login_summer17_07_rudoff.pdf)

[pmem.io](http://pmem.io/)

[Intel's website](https://www.intel.cn/content/www/cn/zh/architecture-and-technology/optane-dc-persistent-memory.html)

[SINA's website](http://www.snia.org/events/non-volatile-memory-nvm-summit)


Goal: Be able to explain the basic concept of persistent memory

_Estimated Reading Time: 1 week_

## Basic concepts of persistent memory based file systems

Read the following two papers:

[持久性内存：从系统软件的角度](https://dl.ccf.org.cn/institude/institudeDetail?id=4237818644973568)

[面向非易失内存的高效能数据组织模式](https://dl.ccf.org.cn/institude/institudeDetail?id=4237814046590976)

[面向持久性内存的存储系统设计与优化](https://dl.ccf.org.cn/institude/institudeDetail?id=4237823525095424)

_A CCF account may be required._

Goal: Be able to explain the basic concept of persistent memory based file systems

_Estimated Reading Time: 4 days_

## Persistent memory based file systems

Persistent memory systems:
[NV-Heaps](https://dl.acm.org/doi/10.1145/1950365.1950380),
[Mnemosyne](https://dl.acm.org/doi/abs/10.1145/1961295.1950379),
[Heapo](https://dl.acm.org/doi/abs/10.1145/2629619),
[Mojim](https://dl.acm.org/doi/abs/10.1145/2694344.2694370)

Read the following papers on persistent memory based file systems

Traditional in-memory file systems: 
[PMFS](http://dl.acm.org/citation.cfm?id=2592814),
[BPFS](http://dl.acm.org/citation.cfm?id=1629589),
[SCMFS](http://dl.acm.org/citation.cfm?id=2063436).

Modern in-memory file systems: 
[NOVA](https://www.usenix.org/system/files/conference/fast16/fast16-papers-xu.pdf),
[HiNFS](http://dl.acm.org/citation.cfm?id=2901324),
[SIMFS](http://ieeexplore.ieee.org/abstract/document/7377090/).

_Some of these papers come with online video or slides that can help you comprehend their ideas. I strongly advise you to google each paper's title because they will definitely make your life easier._

Goal: Understand their ideas, contributions, and design.

_Estimated Reading Time: 4 weeks_

## Basic concepts of distributed persistent memory based file systems

Read the following paper:

[分布式共享内存与内存计算](https://dl.ccf.org.cn/institude/institudeDetail?id=4237829170382848)

[基于RDMA的分布式存储系统研究综述](https://dl.ccf.org.cn/journal/queryArticleById?id=4526110874503168)

_A CCF account may be required._

Goal: Be able to explain the basic concept of distributed persistent memory based file systems

_Estimated Reading Time: 2 days_

## Distributed persistent memory based file systems

Databases:
[FaRM](https://www.usenix.org/system/files/conference/nsdi14/nsdi14-paper-dragojevic.pdf),
[DrTM](https://dl.acm.org/citation.cfm?id=3092701),
[FaSST](https://www.usenix.org/system/files/conference/osdi16/osdi16-kalia.pdf),
[Pilaf](https://www.usenix.org/system/files/conference/atc13/atc13-mitchell.pdf).

File systems:
[Octopus](https://www.usenix.org/system/files/conference/atc17/atc17-lu.pdf),
[Orion](https://www.usenix.org/system/files/fast19-yang.pdf).

Other papers:
[LITE](https://dl.acm.org/citation.cfm?id=3132762),
[Storm](https://dl.acm.org/citation.cfm?id=3325827).

_Some of these papers come with online video or slides that can help you comprehend their ideas. I strongly advise you to google each paper's title because they will definitely make your life easier._

Goal: Understand their ideas, contributions, and design.

_Estimated Reading Time: 5 weeks_

## Coding

Contact me when you finish the above tasks.