# Encrypted Partitioning
## This page explains how I partition my laptop disk to have encryption
The final result will be the following partition table:

| Mount Point | Partition             | Type                 | File System | Suggested Size |
|-------------|-----------------------|----------------------|-------------|----------------|
| /efi        | /dev/sda1             | EFI System Partition | FAT32       | 512 MiB        |
| [LVM]       | /dev/sda2             | LVM - luks           |             | All the disk   |
| [SWAP]      | /dev/mapper/main-swap | Linux Swap           |             | > 512 MiB      |
| /           | /dev/mapper/main-root | Linux x86-64 root    | EXT4        | The rest GiB      |

### Steps
#### Find your disk
Check your disk name:
```
fdisk -l
```
In my case, I will use `/dev/sda`

#### Partition your disk
```
fdisk /dev/sda

g  # WARNING: This will wipe the whole partition table!

# EFI Partition
n
<Enter>
<Enter>
+512M
t
1

# LVM Partition
n
<Enter>
<Enter>
<Enter>
t
<Enter>
lvm

# Save and quit
w
```

#### Formatting the EFI System Partition
```
mkfs.fat -F32 /dev/sda1
```

#### Encryption setup
From `man cryptsetup(8)`:
```
cryptsetup luksFormat <device> [<key file>]
cryptsetup open <device> <name> --type <device_type>
```

Then run:
```
cryptsetup luksFormat /dev/sda2
cryptsetup open /dev/sda2 lvm --type luks
```

#### Create Physical Device
From [Arch Wiki](https://wiki.archlinux.org/index.php/Install_Arch_Linux_on_LVM):
```
pvcreate <device>
```

Then run:
```
pvcreate /dev/mapper/lvm
```
List Physical Volumes
```
pvdisplay
pvscan
```

#### Create Volume Group
```
vgcreate <volume_group> <physical_volume>
```
```
vgcreate main /dev/mapper/lvm
```
List Volume Groups
```
vgdisplay
```

#### Create Logical Volume
```
lvcreate -L <size> <volume_group> -n <logical_volume>
lvcreate -l 100%FREE  <volume_group> -n <logical_volume>
```
```
lvcreate -L 8G main -n swap
lvcreate -l 100%FREE main -n root
```
List Logical volumes:
```
lvdisplay
```

#### Format Partitions
```
mkswap /dev/mapper/main-swap
mkfs.ext4 /dev/mapper/main-root
```

## ATTENTION
In the `pacstrap` command, add `lvm2`

Also enable grub cryptodisk:
```
echo "GRUB_ENABLE_CRYPTODISK=y" >>/etc/default/grub
```

Also add HOOKS to mkinitcpio [from the wiki](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#Configuring_mkinitcpio)