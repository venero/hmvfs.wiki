## What is WARP?
WARP (Write And Read Prediction) is a new feature of HMVFS to exploit 
the different characteristics of DRAM and NVM for quicker access to files.

~~WARP field stabilized!~~

**This page will be updated with the latest design once my paper is accepted.**

Components:
- [Write acceleration](#write-acceleration)
    - [Block size](#block-size)
    - [Precise write](#precise-write)
    - [DRAM-cached write](#dram-cached-write)
- [Read acceleration](#read-acceleration)
- [Access pattern prediction](#access-pattern-prediction)

## Write acceleration
### Block size

> __4KB__ vs. __128MB__, the block size of a very large file.

Appropriate block size according to different granularity of file access
will accelerate file access.

Current block sizes: range from 4KB to 128MB.

### Precise write

*This will a general improvement for HMVFS2.0 instead of __Prediction__.*

> __Write whole page__ vs. __write one byte__, the amount of write of a random access file.

Classify write pattern to `precise` or `normal`.

With `normal` writes, the blocks are written in block granularity (4KB),
like tradictional log-structured file systems do.

With `precise` writes, the blocks are wtitten in byte granularity,
like most in-memory file systems do.

### DRAM-cached write

> __Write to NVM directly__ vs. __write to DRAM as cache and then sync back to NVM__,
the write scheme of frequent writes to the same position.

With DRAM-cached writes, we will cache the writes in DRAM, and only flush
back to NVM when `sync`.

#### Double tree structure

From `node_manager_info` we have `struct radix_tree_root wp_inode_root` (__`radix tree`__)

- Organize inodes, also efficient at flushing dirty inode entries.

Each inode has several DRAM-cached data pages at `struct rb_root rr` (__`red black tree`__)

- Organize data blocks, provide robust search and insert overhead.

## Read acceleration

> __read with layers of indirection__ vs. __`mmap`ed read__

Read acceleration with frequent read files includes two steps:
1. Map file data to kernel virtual address space
2. Read from kernel virtual address space

There are two API for this mapping: `map_whole_file()` and `map_file_range()`.
After both mapping operations, read can be done by `memcpy`ing from `(rw_addr+offset)` to `buffer`.

### vmap_page_range()
Since linux kernel no longer exports `init_mm`, I use `pvmap_page_range()`
instead of `vmap_page_range()` to manipulate page table.

## Access pattern prediction

I'm still thinking ideas for the implementation, but it seems rather straight forward.
Therefore, I postponed designing this part and mainly focus on writing and reading for now.