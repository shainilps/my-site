+++
date = '2026-11-13T00:00:00+05:30'
draft = false
title = 'File System'
tags = ['file-system', 'fuse']
series = ['linux-internals']
+++

If there is any typo or grammar mistake, please don't mind.

[pelican](https://github.com/shainilps/pelican) is my file system which I wrote for fun and is the base for this blog.

Recently I got interested in file systems. I always noticed that part of my OS but I never knew what exactly it did.
Like there are a lot of types of file systems, for example a common one you can find on fedora systems (which i use) is btrfs(better file systems)
I also had xfs on a virtual machine of our company's server (yes we deploy to baremetal like ancient people for the love of it).
I learnt one quirk of these file systems. the virtual machine we had had no disk partition for us to interact with, instead they provided us a
logical volume, an abstraction over disks by linux. that makes sense for a vm because it's very handy. In a
logical volume you can partition, grow volume size and also do RAID like behaviour without much effort.
the logical volume makes an abstraction such that if you have multiple disks it makes a pool of storage and you make
partitions out of that pool instead of managing each partition of each disk. [read more about the logical volume here](https://linuxhandbook.com/lvm-guide/).
So the quirk of the XFS file system was that it can't shrink. meaning if you format a 1G volume with xfs and then you want to
shrink it without losing data, it won't let you. I realised that after giving a surprisingly large
partition to home. but again a mistake like that costs nothing because it's a production server (because storage is cheap, well not really).

So a File System is one of the major components of an operating system, which helps you to store and do
file operations more efficiently. Well there are tons of file systems and we are really not gonna talk
about the types because there are too many to cover and I'm just reading how to design one on my own for
now(more specifically I want to make Distributed FS which is hmm rather concerning for a first try
at this lol).

Since I needed the information to build one I read a book. yes a book. surprising right? because
when I want something more technical or, how should I put it, more in depth, I love to read books. No
hate to LLMs, but their responses feel empty when you are doing something like this (though I do use LLMs
to help me out with different topics).

So basically in a file system there are a couple of parts we need to cover to have a good sense of the system.
Let's go one by one.

**Physical Disks**: The harddisk/SSD is the actual device that stores data. Disks usually write
data in blocks. for example this block size can be 512 Bytes depending on the device. from this point
we now know that computers don't write individual bytes to storage devices, they write in blocks.

**Disk blocks**: Well I said in the last paragraph that physical disks have a block abstraction at the hardware
level. We also have another block level abstraction over the devices in the software layer too. because
physical disk blocks are not really visible to us and it's internal to the driver that writes to the
device. so we make our own disk abstraction over the storage devices. a typical block size can be
512 Bytes to 4KiB. really depends on your file system.

**Super Block**: Super block is basically the first block of the storage device. why this exists is pretty simple:
it stores some meta information such as format of the file system, block size, total blocks,
inode counts, free blocks, free inodes and etc.

**INode**: Inode number is your file's unique identifier in the Inode Table of the file system.
meaning each file and directory (we will know about this part later) has its
own inode number. Inode Table is basically just a Data Structure that maps the inode number to the INode Data,
which has information such as kind (file/dir), permissions, uid, gid, number of links, size in bytes,
access time, modify time, create time, direct block pointers,
indirect pointer and etc.

**File**: Files are probably one of the greatest abstractions of unix systems. In unix systems everything
is a file. even your storage devices are files. isn't that amazing. so files usually consist of an inode number and
a file is basically just the Inode data that gets stored. a file can have any format of name. widely used practice for
files is filename.filetype. If you notice, in the last paragraph I never mentioned that the Inode stores the file name. I will
explain that in the directory section.

**Directory**: A Directory or a Folder is a regular file. really it's just a file whose data is just a
map of filename and inode number. example: (example.txt 102) (main.c 33). From this you now know that
file names just belong to directories.

**link**: In linux if you want to delete a file you need to do the unlink syscall. why do you think it's
called unlink? the reason is pretty simple: each inode has a link from a directory. meaning a
filename -> inode_number creates a link. when the link count goes to 0 the file is deleted or the inode
is deallocated. Linux systems have two concepts, hard link and symbolic link. hard links mean each
file name has the same inode. so if you have a file with inode number 102 and you make the names file.txt and
file2.txt, both don't occupy new space at all, because both just point to the same inode and they are
basically the same file. as for the symbolic link, it's a pointer to the file path. meaning it's a file that
stores information like file2 is located in /home/somewhere/somewhere. anyways you can read more about
it, I won't go into more detail about the symlink and hardlink here.

# How to make a File System?

So after learning the above concepts I wondered how to make my own file system. I got to know
that there are two types of file systems: one that runs in kernel space and one that runs in user space.
FUSE, if you have ever heard of it, lets you run a file system in userspace. In order to understand it we need to
understand how file systems are usually invoked.

usually when you write to a file, a write syscall gets invoked. it then forwards the call to
VFS (virtual file system). Think of it as an interface for all the file systems by the kernel. So
file systems such as xfs, btrfs and etc register their name here. usually in linux you mount the
file system to a directory. this is very interesting, because you can mount / to a 20G partition of a
disk, let's call it A, and then you can mount /home to another partition B which is 100G. and both partitions can
be different file systems. Now when you write to a file the path gets resolved, that's how you know
which directory your file lies in, and then the registered file system driver is invoked to do the operation, such as
write 5 bytes to a file called /home/example.txt.

FUSE also does the same thing, but a kernel level file system is usually registered at kernel level and
it's pretty vulnerable. If your file system crashes you may crash the entire kernel. So a user space file
system like FUSE lets you do file operations in user space. but how? FUSE itself isn't a file
system, it's an interface which registers itself to the VFS. so any file operation related to a FUSE
mounted file system is delegated to FUSE and then FUSE calls your program to
do the operation. usually FUSE won't really call it on its own, we implement the functions for FUSE to call.

so a quick guide on how to make a FUSE file system is [Write a filesystem with FUSE](https://engineering.facile.it/blog/eng/write-filesystem-fuse/)

Now you know how the file system actually works. Now let's design it and see how the different components of a
File System fit together on an actual disk.

Though my file system has one feature you won't encounter in other file systems, which is keeping revisions. meaning I take a
snapshot of every file change at a certain interval. you can access different versions of a file in a very straightforward way.
though I won't really discuss this feature of the file system here. Let's keep the design a little constrained. Let's make a
128MB file system. I'm limiting the size here because it keeps the design simple.

```text
128 MB disk = 32,768 blocks x 4096 bytes

block:  0       1        2        3 - 66        67 - 32767
     +-------+--------+--------+-------------+--------------+
     | super | block  | inode  | inode table |     data     |
     | block | bitmap | bitmap | 1024 inodes |              |
     +-------+--------+--------+-------------+--------------+
       1 blk   1 blk    1 blk     64 blks      32,701 blks
```

each block of our file system will be 4096 bytes. meaning 128MB is split into 4096-byte blocks and we will do operations at this block level.
that makes 32,768 blocks.

Now how does a super block look?

superblock (block 0, first 88 bytes used, rest is zero):

| offset | field           | size | example (128 MB image) | meaning                                 |
| ------ | --------------- | ---- | ---------------------- | --------------------------------------- |
| 0      | magic           | 8    | `PELICAN5`             | marks the image as a pelican filesystem |
| 8      | block_size      | 8    | 4096                   | bytes per block                         |
| 16     | total_blocks    | 8    | 32768                  | blocks in the image                     |
| 24     | inode_count     | 8    | 1024                   | inode slots in the inode table          |
| 32     | inode_bitmap_at | 8    | 2                      | block holding the inode bitmap          |
| 40     | block_bitmap_at | 8    | 1                      | block holding the block bitmap          |
| 48     | inode_table_at  | 8    | 3                      | first block of the inode table          |
| 56     | data_at         | 8    | 67                     | first data block                        |
| 64     | free_blocks     | 8    | 32701                  | free data blocks                        |
| 72     | free_inodes     | 8    | 1022                   | free inode slots (0 and 1 are taken)    |
| 80     | root_inode      | 8    | 1                      | inode of the root directory             |

How the numbers change at 128 MB:

- total_blocks: 128 × 1024 × 1024 / 4096 = 32,768, exactly what one bitmap block can track (4096 × 8 bits), so this is the largest image Pelican supports
- data_at: still 67 (3 + 64 inode-table blocks). The inode count doesn't depend on disk size
- free_blocks: 32,768 − 67 = 32,701
- free_inodes: 1024 − 2 = 1022

super block as you can see stores a summary of your whole disk. there are two things we need to keep track of
which are very important: inode usage and block usage.
for this we can use a bitmap data structure.

bitmap is just an array and you can keep count using the array index. but using a direct array will waste a lot
of storage, because let's say you make an array of 1 byte each. now storing "block 0 is used" in the array would look
like arr[0]=1, but even a byte is too much to store this info if you notice. 1 byte has 8 bits so you can store 8 blocks'
information in one single array index. that is exactly what a bitmap is.

block `n` lives in byte `n / 8`, bit `n % 8`.

eg: block 67 -> 67 / 8 = byte 8, 67 % 8 = bit 3.

mark used: `bitmap[n / 8] |= 1 << (n % 8)`
mark free: `bitmap[n / 8] &= !(1 << (n % 8))`

now let's move on to the next structure, the inode table. the inode table keeps track of every inode you have on your device.
it just stores the info of the data structure as you encode it. in my file system each inode was 256 bytes and they were laid next to each other.
it lived in blocks 3-66 ie 64 blocks (4096 Bytes per block) => 1024 inodes.

example inode (256 bytes):

| offset     | field                                      |
| ---------- | ------------------------------------------ |
| 0          | kind (type + permissions, e.g. `0o100644`) |
| 8, 16      | uid, gid                                   |
| 24         | size                                       |
| 32, 40, 48 | atime, mtime, ctime                        |
| 56         | 12 direct block pointers                   |
| 152        | indirect pointer (unused)                  |
| 168        | nlink                                      |

the data is stored from block 67 onwards. you write to each block, not to bytes, that's the trick.

Well this is about the basics of the file system. Actual File systems follow the same principles but they have more robust
implementations. If you want to write a File system, use the FUSE approach, which will let you run a file system
in user space. so a bug in the file system won't crash your kernel. I'm not planning to write a serious file system
but I would like to make `Pelican` a distributed one.

Happy hacking <3
