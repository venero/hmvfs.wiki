# How to study DPFS?

If you are a new Ph.D. or master student in DDST who wants to follow our ongoing project DPFS, I suggest you follow the steps below:

1. [Persistent memory](#persistent-memory)

2. [Basic concepts of persistent memory based file systems](#basic-concepts-of-persistent-memory-based-file-systems)

3. [Persistent memory based file systems](#persistent-memory-based-file-systems)

4. [Basic concepts of distributed persistent memory based file systems](#basic-concepts-of-distributed-persistent-memory-based-file-systems)

5. [Distributed persistent memory based file systems](#distributed-persistent-memory-based-file-systems)

6. [Coding](#coding)

7. [Linux Kernel Architecture](#linux-kernel-architecture)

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

## Persistent memory systems

Read the following papers on persistent memory systems

|Name|Publication|Year|
|:--:|:--:|:--:|
|[NV-Heaps](https://dl.acm.org/doi/10.1145/1950365.1950380)|ASPLOS|2011|
|[Mnemosyne](https://dl.acm.org/doi/abs/10.1145/1961295.1950379)|ASPLOS|2011|
|[Heapo](https://dl.acm.org/doi/abs/10.1145/2629619)|TOS|2014|
|[Mojim](https://dl.acm.org/doi/abs/10.1145/2694344.2694370)|ASPLOS|2015|

_Some of these papers come with online video or slides that can help you comprehend their ideas. I strongly advise you to google each paper's title because they will definitely make your life easier._

Goal: Understand their ideas, contributions, and design.

_Estimated Reading Time: 2 weeks_

## Persistent indexes
Read the following papers on persistent memory trees

|Name|Publication|Year|
|:--:|:--:|:--:|
|[CDDS](https://www.usenix.org/conference/fast11/consistent-and-durable-data-structures-non-volatile-byte-addressable-memory)|FAST|2011|
|[NV-Tree](https://www.usenix.org/conference/fast15/technical-sessions/presentation/yang)|FAST|2015|
|[wB+-Tree](http://dl.acm.org/doi/10.14778/2752939.2752947)|VLDB|2015|
|[FPTree](https://dl.acm.org/doi/pdf/10.1145/2882903.2915251)|SIGMOD|2016|
|[WORT](https://www.usenix.org/conference/fast17/technical-sessions/presentation/lee)|FAST|2017|
|[FAST&FAIR](https://www.usenix.org/conference/fast18/presentation/hwang)|FAST|2018|
|[BzTree](https://dl.acm.org/doi/pdf/10.1145/3164135.3164147)|VLDB|2018|
|[LB+-Tree](http://www.vldb.org/pvldb/vol13/p1078-liu.pdf)|VLDB|2020|
|[uTree](https://dl.acm.org/doi/pdf/10.14778/3407790.3407850)|VLDB|2020|


_Some of these papers come with online video or slides that can help you comprehend their ideas. I strongly advise you to google each paper's title because they will definitely make your life easier._

Goal: Understand their ideas, contributions, and design.

_Estimated Reading Time: 4 weeks_

## Persistent memory based file systems

Read the following papers on persistent memory based file systems

Traditional in-memory file systems:

|Name|Publication|Year|
|:--:|:--:|:--:|
|[PMFS](http://dl.acm.org/citation.cfm?id=2592814)|Eurosys|2014|
|[BPFS](http://dl.acm.org/citation.cfm?id=1629589)|SOSP|2009|
|[SCMFS](http://dl.acm.org/citation.cfm?id=2063436)|SC|2011|

Modern in-memory file systems:
|Name|Publication|Year|
|:--:|:--:|:--:|
|[NOVA](https://www.usenix.org/system/files/conference/fast16/fast16-papers-xu.pdf)|FAST|2016|,
|[HiNFS](http://dl.acm.org/citation.cfm?id=2901324)|Eurosys|2016|
|[SIMFS](http://ieeexplore.ieee.org/abstract/document/7377090/)|TOC|2016|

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

## Linux Kernel Architecture

[《深入Linux内核架构》](https://item.jd.com/10064468.html)
(a.k.a. _The big red book_)

Read Chapter 1, 2, 3, 8 and 9.

Goal: Understand the basic concepts of Linux and file systems

_Estimated Reading Time: 1 month_
