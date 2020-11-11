# Encrypted Partitioning
## This page explains how I partition my laptop disk to have encryption
The final result will be the following partition table:

| Mount Point | Partition             | Type                 | File System | Suggested Size |
|-------------|-----------------------|----------------------|-------------|----------------|
| /efi        | /dev/sda1             | EFI System Partition | FAT32       | 512 MiB        |
| [LVM]       | /dev/mapper/lvm       | LVM - luks           |             | All the disk   |
| [SWAP]      | /dev/mapper/main-swap | Linux Swap           |             | > 512 MiB      |
| /           | /dev/mapper/main-root | Linux x86-64 root    | btrfs       | 23-32 GiB      |