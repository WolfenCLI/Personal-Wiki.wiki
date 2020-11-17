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

# Install Arch
```
swapon /dev/mapper/main-swap

mount /dev/mapper/main-root /mnt

mkdir /mnt/boot
mount /dev/sda1 /mnt/boot

pacstrap /mnt linux base base-devel neovim lvm2
genfstab -U /mnt >> /mnt/etc/fstab

arch-chroot /mnt/

ln -sf /usr/share/zoneinfo/Europe/Rome /etc/localtime
hwclock --systohc

nvim +/#en_US.UTF-8 /etc/locale.gen
cat << EOF > /etc/locale.conf
LANG=en_US.UTF-8
LANGUAGE=en_US
LC_TIME=en_US.UTF-8
LC_MESSAGES=en_US.UTF-8
EOF
locale-gen

echo HOSTNAME > /etc/hostname

nvim /etc/hosts
# Add a table like:
# 127.0.0.1   localhost
# ::1         localhost
# "$STATIC_IP"    "$HOSTNAME"."$DOMAIN" "$HOSTNAME"

# PICK ONE!
pacman -S --noconfirm amd-ucode
# pacman -S --noconfirm intel-ucode

# Optional!
# These are my packages I usually install
pacman -S --needed --noconfirm wget
wget https://raw.githubusercontent.com/WolfenCLI/arch-install/master/packages -O /tmp/packages
pacman -S --needed --noconfirm - < /tmp/packages

# Root password
passwd
```

From the [wiki](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#Configuring_mkinitcpio)  
Add the `keyboard`, `keymap` and `encrypt` hooks to mkinitcpio.conf  
Also add `lvm2`
```
nvim /etc/mkinitcpio.conf
mkinitcpio -p linux
```

### Systemd-boot
```
bootctl --path=/boot install
```

[From the wiki](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#LUKS_on_LVM)
Mark your LVM root UUID from
```
blkid -s UUID -o value /dev/main/root
```

And create `/boot/loader/entries/arch.conf` editing the UUID and amd/intel ucode
```
title Arch Linux
linux /vmlinuz-linux
initrd /amd-ucode.img
initrd /initramfs-linux.img
options cryptdevice=UUID=<root-UUID>:root root=/dev/main/root
```

Edit `/boot/loader/loader.conf` with:
```
default  arch.conf
timeout  4
console-mode max
editor   no
```

Reboot