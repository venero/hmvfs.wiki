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

