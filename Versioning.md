# Versioning

## Why versioning
An easy way for any application to achieve failure-consistency without modification.

## Snapshot creation
- Flush dirty NAT entries from DRAM to form a new Node Address Tree
    - Follow the bottom-up procedure
- Status information are stored in checkpoint block
- Space-efficient snapshot
- The atomicity of snapshot creation is ensured
    - Atomic update to the pointer in superblock to announce the validity of the new snapshot
    - Crash during snapshot creation can be recovered by undo or redo depend on the validity

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p4.png)

## Snapshot Deletion
- Deletion starts from the checkpoint block
    - Checkpoint cache is stored in DRAM
    - Follows the top-down procedure to decrease reference counts
    - Consistency is ensured by journaling
- Call garbage collection afterwards
    - Many reference counts have decreased to zero

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p5.png)

## Crash Recovery
- Mount the writable last completed snapshot
    - No additional recovery overhead
    - Mount the read-only old snapshots
- Locate the checkpoint block of the snapshot
    - Retrieve files via SFST

![](https://github.com/venero/Markdown/raw/master/hmvfs_wiki/p6.png)