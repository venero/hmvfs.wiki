# Definitions

Most of the code of HMVFS are located in [`/fs/hmfs`](https://github.com/venero/hmfs/tree/venero/fs/hmfs).

|File|Function|
|:--:|:--:|
|acl.c & acl.h|access control list|
|checkpoint.c|checkpoint function|
|data.c|function of data blocks|
|debug.c|debugfs|
|dir.c|directory operations|
|file.c|file operations|
|gc.c & gc.h|garbage collection|
|hash.c|hash function|
|hmfs.h|DRAM structure and headers|
|hmfs_fs.h|NVM structure and headers|
|initfs.c|format|
|inode.c|inode operations|
|namei.c|pathname function|
|node.c & node.h|node operations|
|recovery.c|restore file system|
|segment.c & segment.h|segment operations|
|super.c|super block|
|symlink.c|symbolic links|
|util.c & util.h|additional funtion|
|vmap.c|virtual address space mapping|
|xattr.c & xattr.h|extended attributes|

## Definiton of access, change and modify time in HMVFS
- access (`__le64 i_atime`): read or write file
- modify (`__le64 i_mtime`): contents of file change
- change (`__le64 i_ctime`): status of file change, such as ino, i_size, etc

## Definition of garbage
There is a ground rule in our implementation:

> Whether a block is free is determined by the corresponding bit in the bitmap of [SIT](https://github.com/venero/hmfs/wiki/Structure#segment-information-table-sit), no matter what [BIT](https://github.com/venero/hmfs/wiki/Structure#block-information-table-bit) or the block itself contains.

Garbage in GC is for the block which was once valid in at least one version, but these versions are deleted now. 

For instance:
For HMFS with 10 versions (1-10), block B is valid in version (2-4). Assume we delete versions with a sequence of 2, 3, 4. When version 2, 3 is deleted, the count in BIT decreased from 3 to 2 to 1. When version 4 is deleted, block B is now unlinkable from any VB-Tree (since count has been decreased to 0), this triggers two updates in SIT (actually SIT journal in DRAM): clear this bit in the bitmap and update total valid block count of this segment. The “clear-after-set” operation here will transform block B into garbage, which is an unlinkable and unfreed block.
