= File System =

XLD implements a **VFS** (Virtual File System) abstraction layer over concrete drivers like FAT32.

== Directory Structure ==
The Kernel automatically mounts the main disk.
* **/**: VFS Root (Virtual).
* **/mnt**: Mount point for the physical FAT32 partition.
* **Auto-Bind:** The VFS performs an automatic bind from `/` to `/mnt`. This means accessing `/root/file` is internally transparently translated to `/mnt/root/file`.

== Supported Drivers ==
* **FAT32:** Read and Write support with Long File Names (LFN) internally converted to 8.3.
* **ATA PIO:** Disk driver for communication with PATA/IDE drives.
