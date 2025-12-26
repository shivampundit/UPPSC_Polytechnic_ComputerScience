# Chapter 07: File and Device Management

## 1. Introduction to File and Device Management
File and device management are essential OS functions that provide users and applications with a way to store, retrieve, and manipulate data, as well as interact with hardware devices in a safe and efficient manner.

## 2. File System Concepts
A **file system** is the method and data structure the OS uses to control how data is stored and retrieved. Without a file system, information placed in storage would be one large body of data with no way to tell where one piece of information stops and the next begins.

### File Attributes
- **Name:** Human-readable identifier.
- **Type:** Indicates file format (e.g., .txt, .exe).
- **Location:** Pointer to file’s physical location on disk.
- **Size:** Current file size in bytes.
- **Protection:** Access control information (read, write, execute permissions).
- **Time/Date/ID:** Creation, last access, last modification times, and user ID.

### File Operations
- **Create:** Make a new file.
- **Open/Close:** Prepare a file for use and release it when done.
- **Read/Write:** Retrieve or modify file contents.
- **Delete/Rename:** Remove or change file name.
- **Append, Seek, Truncate:** Add data, move file pointer, or shorten file.

### File Types
- **Text, Binary, Executable, Directory, Special (device files, pipes, sockets).**

## 3. File Access Methods
- **Sequential Access:** Data is processed in order, one record after another. Most common (e.g., text files).
- **Direct (Random) Access:** Data can be read/written in any order using an address or key (e.g., databases).
- **Indexed Access:** Uses an index to locate data blocks, combining benefits of sequential and direct access.

## 4. Directory Structure
- **Single-Level Directory:** All files in one directory. Simple but not scalable.
- **Two-Level Directory:** Separate directory for each user. Improves organization and security.
- **Tree-Structured Directory:** Hierarchical, allows subdirectories. Most common in modern OS.
- **Acyclic Graph Directory:** Allows shared files/directories (links), avoids cycles.
- **General Graph Directory:** Allows cycles, but can complicate traversal and deletion.

### Directory Operations
- **Create/Delete Directory, List Contents, Rename, Traverse, Search.**

## 5. File System Implementation

### Allocation Methods
- **Contiguous Allocation:** Each file occupies a set of contiguous blocks. Fast access but suffers from external fragmentation and file size inflexibility.
- **Linked Allocation:** Each file is a linked list of disk blocks. No external fragmentation, but slow direct access.
- **Indexed Allocation:** Uses an index block to keep track of all file blocks. Supports direct access, but index block can be large for big files.

### Free Space Management
- **Bitmaps:** Each bit represents a block; 0 = free, 1 = allocated.
- **Free Lists:** Linked list of free blocks.
- **Grouping and Counting:** Store addresses of free blocks in groups or as counts.

### File System Consistency
- **Journaling:** Log changes before applying them to prevent corruption.
- **Consistency Checking:** Scan file system for errors after crashes.

## 6. Disk Scheduling Algorithms

### Why Disk Scheduling?
- Disk I/O is slow compared to CPU and memory. Efficient scheduling reduces seek time and improves throughput.

### Algorithms
- **FCFS (First-Come, First-Served):** Simple, fair, but not optimal for seek time.
- **SSTF (Shortest Seek Time First):** Selects request closest to current head position. Reduces seek time but can cause starvation.
- **SCAN (Elevator):** Disk arm moves in one direction, servicing requests, then reverses. Fair and efficient.
- **C-SCAN (Circular SCAN):** Like SCAN, but only services requests in one direction, then returns to start. Provides more uniform wait time.
- **LOOK and C-LOOK:** Like SCAN/C-SCAN but only goes as far as the last request in each direction.

### Example Calculation
Given requests at tracks: 98, 183, 37, 122, 14, 124, 65, 67 (head at 53)
- Calculate total head movement for each algorithm.

## 7. Device Management and Drivers

### Device Drivers
- Software modules that allow the OS to communicate with hardware devices.
- Provide abstraction, error handling, and device-specific operations.

### Buffering, Caching, Spooling
- **Buffering:** Temporary storage to smooth out speed differences between devices and processes.
- **Caching:** Store frequently accessed data in fast memory.
- **Spooling:** Overlap I/O of one job with computation of another (e.g., print spooling).

### I/O Scheduling
- Determines the order in which I/O requests are serviced to optimize performance.
- May use priorities, deadlines, or fairness policies.

### Error Handling and Recovery
- Device drivers and OS must handle errors (e.g., bad sectors, device failures) gracefully.

---
## Advanced Topics
- **Journaling Modes:** Writeback vs ordered vs data journaling; crash consistency trade-offs.
- **Checksums & Integrity:** End-to-end checksumming (Btrfs/ZFS); scrubbing, self-healing.
- **Snapshots & Clones:** Copy-on-write snapshots for backups and testing; reflinks.
- **I/O Schedulers:** deadline, noop, BFQ; tuning for HDD vs SSD; NVMe characteristics.
- **Direct I/O vs Buffered I/O:** Bypass page cache for specific workloads; alignment concerns.
- **DMA & Zero-Copy:** Reduce CPU overhead via scatter-gather, `sendfile`, `splice`.
- **Device Drivers:** Char vs block vs network; kernel interfaces, udev; hotplug and power management.
