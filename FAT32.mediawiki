= FAT32 Filesystem =

The **FAT32** driver provides access to the physical storage device (Hard Disk or Disk Image). It is located in `fat32.c`.

== Features ==
* **Read/Write Support:** Fully capable of reading and writing files.
* **LFN Compatibility:** While the driver primarily uses 8.3 short filenames internally, it includes logic to handle Long File Names (LFN) by stripping invalid characters and spaces.
* **Caching:** Implements a sector cache with a spinlock to reduce disk I/O operations (`fat32_cache_t`).

== Internals ==
* **Cluster Management:** Uses a FAT (File Allocation Table) to track cluster chains.
* **Directory Parsing:** Can traverse directories to find files or subdirectories (`fat32_find`).
* **Mounting:** The driver automatically detects if the partition is FAT32 by checking the BPB (BIOS Parameter Block) signature.

== Limitations ==
* Currently supports only the primary partition found on the Master drive.
* Does not support formatting (mkfs) yet.
