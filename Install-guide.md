# Installation guide

**Watch this steps carefully ! Dragons ahead !**

_We are not responsable for enything that can appears pending the installation (data loss, break computer, burning house, WWIII, etc)_

***

## Requirements

### For binaries

**You will nead at least :**
* 4 Gigs of RAM
* 2 CPU cores at ~2.5GHz
* 30 Gigs of storage
* A working brain

**We recommends, for the best experience :**
* 8 Gigs of RAM
* 4 CPU cores at ~2.5GHz
* All storage you'll need for your personal documents and applications
* A fully working brain

### For compiling

**You will nead at least :**
* 8 Gigs of RAM
* 4 CPU cores at ~3GHz
* 150 Gigs of storage
* A working brain
* A lot of patience (compiling can take a while)

**We recommends, for the best experience :**
* 16 Gigs of RAM
* 6 CPU cores at ~3GHz
* 200-300 Gigs on SSD and more
* A fully working brain
* A lot of patience (compiling can take a while)

***

## Setting up the disk

To install a Linux distro, you need to partition your disk with at least one partition to store the system. I recommend to use a large partition because Stock Linux is source based and the compilation of some packages can sometimes take more than 15 GB !
To partition your disk, I recommend to use the `cfdisk` utility because it's the TUI equivalent to `fdisk` and it's a little bit more intuitive than `fdisk`.

So, all you need to do is to create one partition for your system and, if you're on UEFI BIOS, a UEFI partition.
The UEFI partition needs to be formatted in some FAT filesystem.
Once you've created your partitions. You can format them. Use the `mkfs` utility to do that.
I recommend a FAT32 filesystem for the UEFI partition and an ext4 filesystem for the system partition.
Once all have been done, you can mount the system partition to `/mnt` with this command by replacing `/dev/xxx` with your device file:
