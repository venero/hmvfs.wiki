# Structure

Most of the structures are defined at 
[`hmfs.h`](https://github.com/venero/hmfs/blob/venero/fs/hmfs/hmfs.h)
(DRAM structures) and 
[`hmfs_fs.h`](https://github.com/venero/hmfs/blob/venero/fs/hmfs/hmfs_fs.h)
(NVM structures).

## Overall structure

This is the on-memory layout of HMVFS.

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p1.png)

We divide NVM into two zones that support random and sequential writes, and they are updated at the granularity of bytes and blocks respectively.
Each zone is divided into fixed-size segments, which consists of 512 4KB blocks.

There are 3 sections in the random write zone of HMVFS which keeps the auxiliary information of the Stratified File System Tree.
- __Superblock__ contains the basic information of the file system, such as the total number of segments and blocks.
- [__Block Information Table (BIT)__](#block-information-table-bit) keeps information of every block, such as the start and end version number of the block.
- [__Segment Information Table (SIT)__](#segment-information-table-sit) contains the status information of every segment, it is used for segment allocation and garbage collection.

There are 4 different categories of blocks in the sequential write zone which is the main area of HMVFS: 
__Checkpoint blocks__, __Node address tree__, __Node blocks__ and __Data blocks__.

These blocks are the tree data of the [__SFST__](#stratified-file-system-tree-sfst), which contains all the files’ metadata and data of a certain version.

In DRAM, we store the cache and journals.

We use SIT journal to absorb writes to the SIT on NVM and flush it back to NVM during snapshot creation.

We use a radix tree to record all the updates to NAT in NAT cache, and use them to form a new branch of SFST during snapshot creation

We use a red-black tree for checkpoint information tree to keep all the information of recently accessed checkpoint blocks.
It is used for snapshot creation, deletion and garbage collection.

Node and data blocks are used to construct a file. We don’t have cache for node blocks or data blocks, they are updated in NVM in run time by execute in place (XIP) scheme.

## Node Address Tree (NAT)
Node address tree is a multi-version node address table, which contains:
- [Inode](#inode-structure)
- Indirect node
    ```
    struct indirect_node {
	    __le32 nid[NIDS_PER_BLOCK];
    }
    ```
- Direct node
    ```
    struct direct_node {
	    __le64 addr[ADDRS_PER_BLOCK];
    }
    ```

### Maximum node number
Maximum node number is related to __maximum file number__ and __total size__ of supported NVM.

The number of nodes that NAT allows is:
(512^HEIGHT)*256, which is:

|NAT height|Maximum node number|Maximum total size|
|:--:|:--:|:--:|
|3	|2^35|	128TB|
|4	|2^44|	64PB|
|5	|2^53|	32EB|
|6	|2^62|	16ZB|
|…	|…|	…|

Theoretically, VFST can scale to arbitrarily large size by increasing
the height of NAT, VFST can support arbitrarily large size of files
by offering higher level of indirect pointers.

However, such design comes at a price that the higher the NAT is, 
the longer lookup time of finding NAT entries and 
the more blocks checkpoint() has to write during snapshotting.

## Inode structure
![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p2.png)

We implement a cascade design of file structure, something like that of [F2FS](https://www.usenix.org/conference/fast15/technical-sessions/presentation/lee).

Data blocks contain raw data of files and node blocks include inodes, direct nodes and indirect node blocks, they are the main ingredients to form files. 
An inode block contains not only the metadata of a file, but also direct pointers and indirect pointers.

The cascade design of file structure can support file size up to 2 Terabyte
(which is _roughly_ the size of a triple-indirect pointer can hold, 1024\*1024\*512\*4KB = 2TB )
 and is still efficient for small files with inline data function.
We can add more levels or pointers to expand the maximum file size according to our needs, like:

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p7.png)

## Stratified File System Tree (SFST)
Four different categories of blocks:
- Checkpoint layer (red)
- Node Address Tree (NAT) layer (violet)
- Node layer (blue)
- Data layer (green)

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p3.png)

- All blocks from SFST are stored in the main area with log-structured writes
    - Balance the endurance of NVM media
- Each SFST represents a valid snapshot of file system
    - Share overlapped blocks to achieve space-efficiency
- The metadata of SFST
    - In auxiliary information zone ( [BIT](#block-information-table-bit) and [SIT](#segment-information-table-sit) )
    - Random write updates

# Segment Information Table (SIT)
- Contains the status information of every segment

```
struct hmfs_sit_entry {
	__le32 mtime;	/* segment age for cleaning */
	__le16 vblocks;	/* reference above */
	u8 type;        /* segment type */
	u8 waste;
}
```

# Block Information Table (BIT)
Solved the "Block sharing problem": the corresponding pointer in the parent block must be updated if a new child block is written in the main area.

- Keeps the information of every block
- Update precisely at variable bytes granularity
- Contains:
    - Start and end version number
    - Block type
    - Node ID
    - Reference count

```
struct hmfs_summary {
	__le32 nid;	
	__le32 start_version;   /* start version number */
	__le16 ofs_in_node;	/* offset in parent node */
	__le16 bt;		/* valid bit and type */
	__le32 waste;
}
```

Node ID and block type

|Type of the block|Type of the parent|Node ID|
|:--:|:--:|:--:|
|Checkpoint|N/A|N/A|
|NAT internal|NAT internal|Index code in NAT|
|NAT leaf|NAT internal|Index code in NAT|
|Inode|NAT leaf|Node ID|
|Indirect|NAT leaf|Node ID|
|Direct|NAT leaf|Node ID|
|Data|Inode or direct|Node ID of parent node|