A computer that cannot save information across reboots is not very useful, so we need *persistence*.

But, how does the OS communicate with I/O devices without wasting CPU time while blocking?

# Physical layout

The CPU is connected to other devices via buses of varying speeds. RAM gets the fastest bus, but there are more buses that connect to more devices (PCIe, USB, SATA):
![Different I/O buses](./images/io-buses.png)

This tiered system is to offset costs: each component gets the cheapest bus that doesn't limit its speed.

# The I/O Interface

Different I/O devices work differently, but the operating system access them all the same way: by running regular memory operations on a specific address range.

The different device buses are mapped to a known address range, and the OS communicates with the devices in the same way it would access main memory. Instead of trying to read or write to the data directly though, it writes commands to control the device (memory-mapped I/O).

The values in these addresses are also never cached, since they are also modified by the I/O devices.

> [!NOTE]
> User code cannot access these device addresses. Only the kernel is allowed to control I/O devices.

## How devices are mapped

At boot, the computer's firmware (BIOS) requests each device's address space size, writing a base address in each device's base address registers. Then the kernel reads the mapping. After that, each device's driver does something idk

# The I/O interface

Every I/O device exposes the same interface to the operating system, consisting of 3 registers:
- The status register
- The command register
- The data register

![The IO interface](./images/io-device-interface.png)

The naive way to work with this interface is for the OS to poll the device's status, writing commands or reading data once it's not busy; this is obviously wasteful.

## Interrupt-driven I/O

With interrupt-driven I/O, we avoid polling the device and wasting CPU time. The device will send an interrput once it's ready, causing a context switch back to the driver code.

![Interrupt-driven I/O](./images/interrupt-driven-io-diagram.png)

Interrupts are good if the device's operations are much slower than the time to execute a context switch. Certain devices, such as network interfaces, work in very fast intervals. For these sorts of operations, it's better for the device to buffer its data and poll it in batches.

![Why polling is good sometimes](./images/polling-over-interrupts.png)

If events are rare, choose interrupts. If events are very frequent, choose polling.

## Direct Memory Access

If we use the `data` register as the only access point to the device's memory (programmed I/O), big reads or writes would take very large amounts of memory transfers between the register and RAM.

![Programmed I/O vs DMA](./images/programmed-io-vs-dma.png)

With DMA, the CPU just tells the device what to read/write and the address to write to/read from. The DMA controller handles the actual data transfers, with the device generating a single interrupt once the full operation is completed.

To handle multiple requests, the OS keeps a ring buffer containing all requests, writing the address to the start of the buffer to the device at boot (?). The driver code will then add requests at the tail, and the device's controller reads the head, marking requests as done as it completes operations.

### DMA and virtual addresses

Since DMA works with physical addresses, if a device tried to write a bunch of data contigously it could violate the page mappings allocated to the program.

This is handled by the driver: it divides the operation by word size and maps each word to its physical address. This is known as *scatter-gather DMA*.

# Device driver operation

Device drivers are kernel code. They have different responsibilities:
- Initialization
    Find the device, map registers, setup buffers and request rings
- Handle requests
    Translate `read`/`write` syscalls to specific device instructions
- Handle interrupts
- Cleanup
    Stop the device and deallocate resources initialized by the driver

# Hard disks

All I/O devices are addressed by *logical block addresses*, with block sizes between 512B and 5KB. These logical addresses function much like virtual memory addresses.

This mean that, despite the physical layout of the device, the OS always seems teh same flat array of blocks.

In the case of hard disks, the cost of reading can vary significantly based on the physical distance between the blocks: let's see why that is.

## Inside hard disks

This is the layout of a hard disk:
![Inside a hard disk](./images/hard-disk-internals.png)

The disk has multiple platters and heads. Each platter has 2 sides, so it gets 1 head per side. The platters are divided in sectors (blocks), and are spun by the spindle. The heads are moved linearly by arms to the correct spot in the disk to read sectors on a particular track. Once the platter spins under the head, the sector can be read. The group of sectors that are vertically aligned on each platter is called a cylinder.

A disk that runs at 7200 RPM makes 120 revolutions per second, meaning 1 revolution takes 8.33 ms. This is the biggest factor in why hard disks are so much slower than RAM/SSDs.

> [!NOTE]
> Because of angular velocity, outer tracks spin faster than inner tracks, meaning they're faster to access. It's the OS's job to choose how to layout data for the best performance.

### Drive cache

Drives have a DRAM cache that can hold data read in advance and allows a write to be marked as completed before the data is actually writte to the platter.

## Calculating performance

For the OS to be able to optimize data accesses to drives, it has to know how long any request will take.

Each HDD request has 3 steps:
- Seek
    The arm moves to the right track. Takes ~1ms for adjacent tracks, ~4-9ms on average. Grows less than linearly with distance (due to accel/decel).
- Rotation
    The correct sector rotates under the head. Takes half a revolution no average
- Transfer
    The data is accessed. Time depends on the drive's bandwidth; negligible compared to the other 2 steps.

So, the total time for a request is $T=T_\text{seek}+T_\text{rotation}+T_\text{transfer}$.

Example calculation:
![Rough HDD request time calculation](./images/hdd-request-time-calc.png)

Clearly most of the time is spent waiting for the drive's components to move to the right spot. This is why optimizing where data is stored is so important: sequential accesses cost much less since we can make use of the platter's rotation.

![Random vs sequential access times](./images/random-vs-sequential-hdd-access.png)

The OS can use this information to reorder request to optimize for sequential accesses.

## HDD request scheduling

The OS needs to schedule I/O requests to optimize for HDD accesses.

Processes send their I/O requests to a queue. The I/O scheduler is responsible for choosing who gets to access the drive from the queue.

The I/O scheduler faces similar challenges the CPU scheduler does.

### Algorithms

We use head track movement as a measure.

- First come first serve
    Simply serve the requests in arrival order. This algorithm is fair but slow.
- Shortest seek time first
    Analogous to CPU SJF. Greedy algorithm: considers only the next closest request, doesn't consider the shortest global path. Can cause starvation.
- SCAN/elevator
    Sweeps the platter, serving incoming requests on the way and reversing once it reaches the last track. Avoids starvation, but requests wait unevenly: requests in the middle of the platter get served more often.
- C-SCAN
    Same as SCAN, but only serves in one direction, resetting quickly once it reaches the end. Moving across the whole platter is fast since the head doesn't have to accelerate and decelerate.
- LOOK
    Same as SCAN but only move between the first and last requests along the tracks.
- C-LOOK
    LOOK with the C-SCAN approach.

Real systems usually use a variant of LOOK/C-LOOK, since it offers even waits with good average travel time.

We only consider track travel time since that's what the OS knows. The device itself has more information, and so will reorder requests sent by the operating system to optimize further.

# Solid State Drives

Solid state drives work more like RAM than a hard disk: access times aren't dependant on the internal physics of the device; randomized access is always the same speed.

SSDs can't overwrite: they must delete and write in 2 separate steps. Because of this, overwriting is always done by writing to a new location, then deleting the old one later. Since randomized access is not slower, this doesn't cause any overhead.

## Layout

An SSD contains a controller, DRAM, and several *NAND chips*. Each NAND chip contains several *dies*, which work in parallel. Each die contains 2-4 *planes*. Each plane has ~thousands of *blocks*. Each block has ~256 *pages*, which are rows of *cells*.

The minimum deletion unit is the block. The minimum read/write unit is the page.

Cells work by maintaining a certain level of voltage, based on the cell's size in bits, which encodes which bits are active.

![Bits per cell](./images/bits-per-ssd-cell.png)

## Using flash memory

Reading a page costs \~25-100 us. Writing ("programming") an (erased) page costs \~200-900 us. Erasing a block costs \~2-5 ms.

Programming a page can only change bits from 1 to 0. Erasing sets all bits back to 1.

A naive way to overwrite a page is to copy the whole block into RAM, erase the block, then write back all the pages with the one targeted page modified. Obviously, this is very wasteful. The better approach is to write the modified page in a *new* location, and reading from that new location instead of the old one.

### Wear

Flash memory is not perfect:
- Erasing and programming slightly damages the SSD
- Data fades over time if left static
- Reading a page slightly affects its neighbors

The biggest damage is done by erasing. The SSD's controller optimizes operations to reduce the number of erases, increasing lifetime.

## Flash translation layer

The operating system needs a unified interface for interacting with I/O devices, it doesn't care about optimizing flash memory lifetime. It's the firmware that abstracts away the details of managing flash memory.

The *flash translation layer* is part of the SSD's firmware, and it sits between the physical NAND chips and the operating system to provide the interface the OS needs.

### Address mapping

The FLT must do some address mapping to keep track of where overwritten pages actually are.

In the SSD's DRAM lives a table that maps logical addresses to the physical pages inside the NAND chips. Once a page is overwritten, the table is updated to point to the new physical page, and the old one is marked as *stale*.

Though, if we wanted to map each page, we'd need a very large amount of RAM: with 4kB pages and 4B/page, we'd need around 1 MB per GB of storage. Mapping blocks doesn't work since then the minimum operable unit becomes a block (256 pages). There's a hybrid approach?

### Garbage collector

Stale pages are cleaned up periodically by the *garbage collector*.

The garbage collector's logic is:
1. Pick victim blocks
    Find blocks with a lot of stale pages; minimizes copying valid pages
2. Copie still valid pages to free blocks
3. Update the mapping table
4. Erase the victim(s)

Garbage collection runs when the drive is idle, but must be run forcefully under heavy write loads.

This process causes *write amplification*: each write by the host actually costs more than 1 write, scaling with the number of valid pages in the victim block.

With $n=$ pages in a block, $v=$ valid pages, the formula for write amplificaton is (lower = better): $$
\text{WAF}=\frac{\text{total writes}}{\text{requested writes}} = \frac{n}{n-v};\text{ or } \frac 1{1-u} \text{ with } u=\frac vn \text{ being the fraction of valid pages}
$$

#### Over-provisioning

Drives often have more storage than they report to the operating system, known as *over-provisioning*.

Over-provisioning reduces WAF, since if every block is full most blocks will have very few invalid pages. With more spare blocks, they need to be erased less often, leading to more invalid pages and thus lower WAF.

### Wear leveling

It's advantageous to have blocks age at roughly the same rate, since one dead block can ruin the drive. This is known as *wear leveling*, and it can be implemented in 2 ways:
- Dynamic wear leveling
    Prioritize writing the least-aged free block
- Static wear leveling
    Periodically move cold data to young blocks

The FTL also manages dead blocks by replacing them with spare blocks from the over-provisioned area.

---

Full walkthrough of a memory access:
1. OS sends `write(LBA 1000)`
2. FTL picks an erased page and programs it
3. Map entry of `LBA 1000` points to the new page
4. Old page is marked stale
5. At some point the GC picks the block with the least valid pages, copies them and erases the block

The erase uses one program/erase cycle. New writes are sent to the least worn blocks, and over-provisioning increases the chance that there are enough free blocks.

## IOPS

Another metric for device performance is *I/O operations per second* (IOPS). SSD NAND chips work in parallel, which increases the number of requests it can handle per second.

$$
\text{IOPS} = \frac{\text{max queued requests}}{\text{drive latency}}
$$

The max queued requests is determined by the max level of parallelization the device can handle.

## Lifespan

A drive's lifespan is proportional to the number of P/E (program/erase) cycles its flash can handle and inversly proportional to write amplification: $$ \text{TBW (terabytes written)} = \frac{\text{capacity (TB)}\times \text{P/E cycles}}{\text{WAF}} $$

### Tricks

File deletions are entirely handled by the filesytem, the drive sees no change. `TRIM` is a message that the OS can send to the drive to forcefully mark them as stale. This increases the number of invalid pages, lowering WAF.

On Linux, this is sent periodically, or on every deletion if the drive is mounted with a specific option.

---

The drive's cache is volatile, so it could say it's done with a write before the data has been made persistent. *Flushing* makes sure the data is actually written before the drive answers.

# Linux I/O schedulers

Shortest-time-to-complete-eqsue scheduling could starve requests. Real schedulers use *deadlines* to avoid starvation.

Every request gets a time limit. If a request's limit is about to exipre, it is served next, regardless of time-to-complete.

Reads get quick deadlines, since processes will be waiting on them. Writes can afford to get long deadlines, since the data can sit in memory for a bit.

## `mq-deadline`

This scheduler is what Linux uses for HDDs.

New requests are sent to 2 queues, one sorted by LBA and one FIFO queue with deadlines. Normally, the scheduler picks the next request from the sorted queue, but if a request in the FIFO queue has passed its deadline it is served first.

## `none`

Only merges adjacent requests. Used for NVMe SSDs.

## `bfq`

*Budget fair queueing*, optimizes firness/latency.

## `kyber`

Tries to meet a latency target.

---

> [!NOTE]
> The scheduler sends requests to the device driver, which can also queue and reorder requests based on the current drive geometry (if hdd).

# The filesystem

User programs don't interact directly with I/O devices, they use the *filesystem*, an abstraction provided by the OS.

## Files and directories

The fundamental abstraction of the filesystem is the file.

Storage devices just offer an array of blocks, but that would be inconvenient for individual programs to keep track of. So the filesystem offers named groups of blocks (files), handling all bookkeeping itself.

> A *file* is a named, variable-length, persistent sequence of indexable bytes.

Files have a name that is used by programs, but they also have an *inode number*, used by the filesystem. An inode, or index node, is a record that describes the file and its properties. The inode is unique for each file in the filesystem.

> A *directory* is a special file that contains mappings of its contents' filenames to their inode numbers.

Every directory contains itself, `.`, and its parent, `..`.

Files have *paths*, which are walks from a directory to the file itself: when the OS sees `/home/me/my_file.txt` it has to walk from the root directory to `home`, then `me`, and finally `my_file.txt`. A path that doesn't start with `/` is a relative path, meaning it starts at process' the current working directory.


## Opening files

The C API for *opening* a file is:
```c
#include <fcntl.h>
int open(const char *pathname, int flags, mode_t mode);
```

When called, this system call:
1. Resolves the pathname
2. Checks permissions
3. Creates an *open file entry* in the kernel's *open file table* with some data about the file
4. Returns a file descriptor, a *handle* to the entry in the open file table

The possible flags are:
![Flags for `open`](./images/open-syscall-flags.png)

Each process has a unique *file descriptor table*, containing all its open files. The first 3 file descriptors are conventionally assigned to stdin, stdout, and stderr respectively. Calls to open will return the first unoccupied integer in the file descriptor table.

Entries in the FD table contain a reference to the kernel's open file table, which itself contains a pointer to the file's inode.

The open file entry also contains the current byte offset inside the file, advanced by `read` and `write` calls, the number of references to the file, and the flags.

Processes can open the same file multiple times. This will return a *different* file descriptor for each call, and will create multiple entries in the open file table for the same file.

These table entries take up memory, so once done using a file it should be *closed* with the `close(fd)` syscall. `close()` decreases the file's reference count in the open file table by 1; its open file table entry will then be freed once the reference count reaches 0.

## Interacting with files

The C API for reading a file is:
```c
#include <unistd.h>
ssize_t read(int fd, void *buf, size_t count);
```

This call will read `count` bytes from `fd`, starting at its offset, into `buf`, returning the number of bytes read or -1 if an error occurred.

It returns the number of bytes read since the cursor could reach the end of the file before having read the requested bytes.

The C API for writing a file is:
```c
#include <unistd.h>
ssize_t write(int fd, void *buf, size_t count);
```

This call will copy `count` bytes from `buf` into the file at its current offset (unless the file was opened with `O_APPEND`; in that case writes will always move the cursor to the end first), returning the number of bytes written, which can be smaller than `count`. It is good practice to handle that case.

To move the offset in a file without reading or writing:
```c
off_t lseek(int fd, off_t delta, int whence);
```

This will move the cursor by `delta` bytes relative to `whence`, returning the new offset. The `SEEK_END` and `SEEK_CUR` macros return the last byte and current offset, respectively

### The page cache

`write` doesn't actually write data to disk immediately. It first writes to the *page cache*, a pool of frames in kernel memory used for file data. The kernel keeps a per-file table mapping the files' page numbers to the cached frames, checking that first before interacting with the storage device.

When a cache page is written, it is marked as *dirty*. The kernel then periodically flushes the page cache, writing all dirty pages to disk.

`reads` also check the cache first. On a miss, it reads the file's data into the cache.

If a program wants to make sure that written data was actually written to disk, it can use `fsync(fd)` or the `O_SYNC` flag when opening the file.

## Sharing open files

When a process calls `fork()`, its FD table is also copied, increasing each FD's reference count in the corresponding open file entries.

Shared FDs also mean shared offsets (modified atomically by the kernel).

A process can also manually create multiple references to the same open file entry:
```c
int dup(int oldfd);
int dup2(int oldfd, int newfd);
```

`dup` takes a file descriptor, creates a new FD pointing to *the same* open file entry as it, and returns the newly created FD. `dup2` makes `newfd` point at what `oldfd` is pointing at.

> [!NOTE]
> `exec()` keeps the previous FD table; this is how shell redirection can be implemented.

# Filesystem implementation

Let's assume we have a 1MB drive made up of 256 4kB blocks, each divided in 256B sectors. We'll see how a filesystem could be implemented on such a disk, making note of how much space is left after the filesystem creates its data structures.

![Our assumed disk](./images/toy-filesystem-disk.png)
*Values for our presumed disk*.

## Data structures

The filesystem must keep 4 kinds of information:
1. File data
    Files' actual bytes (including directories); *data region*
2. File metadata
    Size, owner, permissions; *inode table*
3. Free space record
    Keeps track of what blocks and inodes are in use; *inode bitmap* and *data bitmap*
4. Filesystem parameters
    Allocated size, region start offsets; *superblock*

On our disk, the filesystem's metadata takes up a total of 7 blocks: 1 (the minimum) for the superblock, inode bitmap, and data bitmap, and 4 for the inode table. The rest is free for files and directories.

### Inode table

Contigous array of inode slots (64 in our case). Slot 0 is reserved as invalid, slot 1 is reserved for bad blocks, slot 2 is the root directory.

### Bitmaps

The inode and data bitmaps are arrays of singular bits. Each bit is 1 if the object is allocated, 0 otherwise. In the inode bitmap, bit $n$ refers to inode $n$. In the data bitmap, bit $n$ refers to block $n + 7$ (offsets by the size of the metadata).

To find if inode $i$ is free, we read byte $i/8$'s $i \mod 8$th bit.

A freshly formatted disk will have only bits 0, 1, and 2 set. 0 and 1 are reserved, 2 is the root directory.

To allocate a new inode, scan the bitmap until the first unset bit, then set it to 1.

Allocating blocks in the data bitmap is the same, just with an offset. Though there are multiple allocation policies: instead of always allocating the first free blocks, filesystems often prefer blocks near the file's inode.

Freeing a block is the same process but in reverse. A block is freed after `unlink` causes a file's link count to reach 0.

Some filesystems use other ways to track free blocks instead of bitmaps.

### Superblocks

The superblock is the first block read by the kernel when mounting the filesystem.

![Superblock fields](./images/superblock-fields.png)
*Information in the superblock*.

### Block groups

The layout we saw is actually repeated in groups called *block groups* in ext filesystems. This is done so that files' data sits near their metadata, allowing for faster access on HDDs.

This requires another "super-superblock" to keep track of the groups.

### Inodes

Entries in the inode table hold some attributes:
- File type
- File size
- Owner and group information
- Permissions
- Last access time
- Last modification time
- Last inode change
- Hard links

And *block pointers*, which hold pointers to the disk blocks that hold the file's data, or to blocks which themselves contain references to blocks (up to 3? levels of indirection). Having indirect block pointers allows keeping the inode table entry size fixed while not limiting file size.

![Inode table entry](./images/inode-table-entry.png)

So, starting from inode number $i$, to get that file's data we have to first figure out where in the inode table that entry is, since it's spread across different blocks. The formula for finding the block is: $\text{inode table block offset (3)} + i \div \text{inodes per block (16) (floored)}$. The byte offset for the entry will then be: $i \mod \text{inodes per block (16)} * 256$.

#### Extents

Memorizing lots of pointer blocks could get expensive for large files. *Extents* alleviate this on contigous files: they store contigous blocks as (first logical blocks, length, first physical block). Extents are also stored inside the inode table entry.

### Directories

A directory is stored as an inode, just like other files. The difference is that in its data blocks it keeps a list of records describing other files.

Each record has these fields:
- Inode number of the file
- Length of the record
    Will stretch to the end of the block for the last entry
- Length of the record's name
- File type
- Name (will be as long as specified earlier)

![A directory](./images/directory-inode-and-block.png)

Sizes:
![Directory entry field sizes](./images/directory-record-size.png)

Deleting a file in a directory causes the `rec_len` field in the previous entry to be increased by the deleted entry's `rec_len`, leaving the gap as free. The free space can then be reused by new entries if they fit.

Using `rec_len`, the filesystem can search inside the directory for the requested file. But a linear scan could be too slow for large directories; for this, ext3 and ext4 keep a hash tree index for large directories to lookup paths in logarithmic time.

# Filesystem efficiency

Considering the implementation, let's investigate the actual cost of using a filesystem.

We'll count the number of block reads from disk. As a reminder, reading from disk is ~1000-100,000x (SSD/HDD respectively) slower than reading from RAM.

Some rules for counting block accesses:
1. The unit of accesses is 1 block (4kB in our example)
2. A path walk starts at the root inode, stored in the supeblock
3. Within one system call, a block is read at most once, then reused for successive accesses
4. Modifications to a block are written once at the end of the call
5. The inode of an open file sits in memory until it is closed
6. No caching (for now)

## Reading a file

First we need to walk the file path. The process for looking up a path is:
1. Read the inode of the current directory
2. Read the data block
3. Search for the next step in the path
4. Repeat until the file is found

So, we have 2 reads for each directory in the path (inode block and data block), then one more for the target file's inode. So, for the path `/home/jake/notes.txt`, we need *at most* 7 block accesses (to just open the file); it could be less if some of the inodes share a block. After this, the file's inode will stay in memory until it is closed.

Just opening the file took <= 7 drive reads. We can see this scales with the "depth" of the path.

If the contents of the file fit in a single block, a full `read` will only cost an extra block read, totaling <= 8. Otherwise, the cost depends on the level of indirection of the requested byte: each level adds a block access.

Closing the file only frees the inode from memory, and so costs no extra reads.

## Writing a file

Writing or creating a file costs more than reading.

To create a new file, the kernel must add an inode table entry, change a bit in the inode bitmap, add the file's name to its containing directory's data block, and change the directory's modification time. Modifications to the metadata structures are done at the same time at the end.

To write to an opened file, it must (potentially) allocate a new block in the data bitmap, write to the data block, and change the file's inode.

### Creating the file

Steps:
1. Find the directory
    Same cost we saw with reading, except we don't need to access the file's data, so we don't add the last read.
2. Choose an inode
    **Read** the bitmap, find the first 0 bit, and set it. Then we need to **read** the entire block that the inode will be written to, since to write just one inode we need to write the whole block.
3. Update data structures
    Create the new inode entry in memory, **read** the parent directory's inode **and** data block, add the file name to it and update the `rec_len` field of the last record, and update the parent inode's modification time. Reminder that these modifications are only in memory for now.
4. Write modified blocks
    Will cost 1 write for each unique block modified in previous steps.

### Writing data to the file

Steps:
1. Choose a data block
    **Read** the data bitmap, find the first free bit(s) and set it, updating the file's block pointers. We're assuming the file is opened, so its inode is already in memory.
2. Allocate and write blocks
    No need to read the previous contents of the file since we are overwriting, so only costs the write. Also must update the inode.

---

Writes cost more, since to update metadata we must both read it and write it back.

## Caching

We've assumed a *cold start* on each filesystem call. Let's now see how caching recently used blocks can reduce the number of disk operations needed for the filesystem.

The kernel checks the [page cache](<./Persistence.md#The page cache>) first to check if a block is already in memory. If it isn't, it reads from disk and adds it. The page cache holds every type of block: inodes, bitmaps, data.

This works very well for files in the same directory opened sequentially: the entire path up to the file will already be in cache, and so the only read needed is the file's inode.

There are also 2 other caches used for filesystem operation:
- Inode cache
    Holds *decoded* inodes for currently and recently opened files
- Dentry (directory entry) cache
    Holds (directory inode, file name) to inode number pairs

Usually, when the cache is full, the least recently used page is evicted.

### Write buffering

Another strategy to reduce disk operation is *write buffering*: the `write` call only writes to cache. Another process will then write all dirty cache pages at once at a later point.

This reduces writes when modifying the same block multiple times, and also increases the process' CPU time, since `write` doesn't block.

The downside is that buffered writes aren't yet made persistent, potentially causing data loss.

There are ways to ensure that data gets written to disk immediately:
- `fsync(fd)`
    Once this returns, `fd`'s data and metadata is on disk.
- `fdatasync(fd)`
    Once this returns, `fd`'s data is on disk.
- `O_SYNC`/`O_DSYNC` options
- `sync`/`syncfs`

## Filesystem inconsistencies

A power loss can cause the filesystem to become inconsistent. For example, a call could have written the inode bitmap, but never actually created the inode in the inode table.

![Some possible inconsistencies](./images/filesystem-inconsistencies.png)

### `fsck`

Linux has the `fsck` tool, which examines the filesystem's data structures to check for and repair inconsistencies.

Some of the checks are:
- Every inode marked used is reachable from a directory, and every directory entry leads to a used inode
- Every link count is correct
- Every block belongs to at most one file

Since this must read all metadata on disk, `fsck`'s cost scales with the disk's size.

### The journal

A way to prevent inconsistencies is the *journal*.

An area of the disk is reserved as the journal. Every time a read is initiated, the kernel writes a piece of data marking the start of a transaction to the journal together with the blocks which need to be written, and then an indicator that the transaction is finished. After that, it writes the blocks to their final destination on disk. Then the data written to the journal is freed so that it can be reused.

If the crash happens before the transaction end indicator, the transaction is ignored. If it happens TODO

Obviously, this means doubling the cost of writes.

todo: last bit of filesystem implementation II#Section 5
