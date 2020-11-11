These are my notes on how I personally like to install my own Arch setup. I use a tiling Window Manager and have my own dotfiles.  
For the Ansible installation, you need to first manually do the setup and then use a second PC to run the Ansible playbook.  
This guide mostly follows the [official wiki's guide](https://wiki.archlinux.org/index.php/Installation_guide).

Table of content
  * [Setup](#setup)
  * [Install](#install)
  * [Script](#script)

# Setup
Start the Bootable drive and select the first option:  
![Bootloader](https://i.imgur.com/LMrdO1F.png)  
It should boot to this screen:  
![boot Screen](https://i.imgur.com/ShI8f2X.png)  

### Keyboard configuration
You can list all the keyboard keymap by using
```bash
ls /usr/share/kbd/keymaps/**/*.map.gz
```
And select one with:
```bash
loadkeys de-latin1
```

### Verify UEFI Bios
```bash
ls /sys/firmware/efi/efivars
```
If the command return no error, you can use the UEFI install

### Internet
#### Desktop
If you're on a desktop, check if you're connected by running
```bash
ip a
```
#### Laptop
If you're on a laptop and need wifi, use `iwctl` [link](https://wiki.archlinux.org/index.php/Iwd#iwctl)
```bash
iwctl
device list
station list
station <wlan card> scan
station <wlan card> get-networks
station <wlan card> connect <SSID>
```

At the end, try pinging anything, it should answer back:  
![ping test](https://i.imgur.com/cqC6Ae0.png)

### NTP
Network Time Protocol
```
timedatectl set-ntp true
```

### Partitions
(TODO: Encrypted option: https://gitlab.com/jsherman82/notes/blob/master/arch.md#installation-procedure-encrypted-lvm-on-efi)
I'm gonna assume Arch is going to be the only operating system on the hard drive, if not you will have to skip re-creating a whole partition table and edit the current one you have.  
List all drives:
```bash
fdisk -l
```
For encrypted installs go to [Encrypted Partitioning](https://github.com/WolfenCLI/Personal-Wiki/wiki/Encrypted-Partitioning)  
Note the one you want to install Arch to (`/dev/sda` for example, without any number at the end).  
My setup will use the following partitions:  

| Mount Point | Partition | Type                 | File System | Suggested Size |
|-------------|-----------|----------------------|-------------|----------------|
| /boot/efi   | /dev/sda1 | EFI System Partition | FAT32       | 512 MiB        |
| /           | /dev/sda2 | Linux x86-64 root    | btrfs       | 23-32 GiB      |
| [SWAP]      | /dev/sda3 | Linux Swap           |             | > 512 MiB      |
| /home       | /dev/sda4 | Linux /home          | EXT4        | The rest       |

```bash
fdisk /dev/sda  # WARNING: use the correct drive
p  # prints the partition table
g  # creates a new GPT
n  # new partition
<Enter>  # Partition number 1, automatically filled in
<Enter>  # Start sector as soon as possible
+260M  # Dimension 260 MiB
t  # Change partition type
1  # Output should be: Changed type of partition 'Linux filesystem' to 'EFI System'

n
<Enter>
<Enter>
+32G
t
2  # This time we need to select the partition number. you can see the partition number from the end of 'sdaX' from command p (X is the number)
24

n
<Enter>
<Enter>
+8G  # I usually make as much Swap as RAM in the system except from > 8GB RAM I always set 8GB Swap
t
3
19

n
<Enter>
<Enter>
<Enter>
t
4
28
```

Now, after giving the command `p` it should look something like this:
![partitions](https://i.imgur.com/lJ8qIZE.png)

If it's correct, go ahead and give the `w` command to write the changes on disk.  
You can confirm the changes by executing `fdisk -l` again.  

### Formatting
Assuming you have the same partitions as the example above

```bash
mkfs.fat -F32 /dev/sda1
mkfs.btrfs /dev/sda2
mkswap /dev/sda3
swapon /dev/sda3
mkfs.ext4 /dev/sda4
```

To check use
```bash
lsblk -f
```
![file systems](https://i.imgur.com/C9ZApwr.png)

### Mounting
I'm using `/dev/sda2` cause that's my root partition. `/dev/sda1` is the EFI and `/dev/sda4` is my home.
```bash
mount /dev/sda2 /mnt
mkdir /mnt/boot
mkdir /mnt/boot/efi
mkdir /mnt/home
mount /dev/sda1 /mnt/boot/efi
mount /dev/sda4 /mnt/home
```

### Installing on Drive
**Add `lvm2` if you're using LVM/Encryption**
```
pacstrap /mnt base base-devel linux linux-headers linux-firmware
genfstab -U /mnt >> /mnt/etc/fstab
```

### CHROOT and configuration
```
arch-chroot /mnt
systemctl enable NetworkManager
```

#### Time zone
```
ln -sf /usr/share/zoneinfo/Europe/Rome /etc/localtime
hwclock --systohc
```

#### Localization
```
vim /etc/locale.gen
```
Uncomment `en_US.UTF-8 UTF-8`  

open `/etc/locale.conf` and write:
```
LANG=en_US.UTF-8
LANGUAGE=en_GB:en
LC_TIME=en_US.UTF-8
LC_MESSAGES=en_US.UTF-8
```

```
locale-gen
```
I USE THE US LAYOUT ON ALL MY KEYBOARDS

#### Hostname
change "wolfencli" to your hostname
```
echo "wolfencli" > /etc/hostname
```
```
vim /etc/hosts

# ADD THE FOLLOWING TO THE FILE
127.0.0.1	localhost
::1		localhost
192.168.0.105	wolfencli.wolfen wolfencli
```

### More needed packages
```
pacman -S vi vim nano sudo zsh man-db man-pages texinfo openssh networkmanager wpa_supplicant wireless_tools netctl dialog dhcpcd gcc make
```

#### Root password
**IMPORTANT**  
```
passwd
```

### Bootloader
```
pacman -S grub efibootmgr dosfstools os-prober mtools
grub-install --target=x86_64-efi /dev/sda
```

### Microcode
AMD:
```
pacman -S amd-ucode
```
INTEL:
```
pacman -S intel-ucode
```

```
grub-mkconfig -o /boot/grub/grub.cfg
```

### Video drivers
Choose one from
```
xf86-video-amdgpu
xf86-video-ati
xf86-video-intel
virtualbox-guest-utils xf86-video-vmware
nvidia nvidia-utils
```

For intel or amd:
```
pacman -S mesa
```

### Prepare Desktop Environment
```
pacman -S xorg mate awesome lightdm lightdm-gtk-greeter xterm picom alacritty btrfs-progs
```

### Get Audio working
```
sudo pacman -S alsa-utils alsa-plugins alsa-lib
sudo pacman -S pulseaudio
```

### For laptops
#### Battery
```
pacman -S acpi acpid
```

#### Screen backlight
```
pacman -S light
```
Add then your future users to the `video` group

### Done!
Now press `ctrl + d` to exit the chroot and type `reboot`

# Install
Login as `root` using the password you set up earlier at the `Root password` step

#### Change root shell to zsh (Optional)
```
chsh -s /bin/zsh
```
you will have to login again to see the changes

### User creation
```
useradd -m -G wheel,video -s /bin/zsh -U wolfencli
passwd wolfencli
```
Now you can press `ctrl + d` to exit from root and login as `wolfencli`.  
If you've installed and set `zsh` as shell you will be asked to make a choice, press `0`

### Sudoers configuration
```
su
vim /etc/sudoers
```
Scroll until you find `root ALL=(ALL) ALL` (or `/root` to search on vim) and copy the line putting your username instead of root  
Alternatively, if you follow this guide and add you user to the wheel group, you can uncomment the line starting with `%wheel`

### Activate Services
```
sudo systemctl enable NetworkManager
sudo systemctl enable lightdm
```

### Wifi
```
nmtui
```

### Packages to install
```
sudo pacman -S wget firefox ark
```

### Touchpad support for tapping
edit `/etc/X11/xorg.conf.d/70-touchpad-settings.conf` with:
```
Section "InputClass"
    Identifier                   "Touchpads"
    MatchIsTouchpad              "on"
    Option    "Tapping"          "on"
    Option    "NaturalScrolling" "true"
EndSection
```
`libinput(4)`

# Script
Follow this guide all the way UNTIL [the chroot step](https://github.com/WolfenCLI/Personal-Wiki/wiki/Arch-install#chroot-and-configuration) (included)  
Then follow the README of my [Arch install Repo](https://github.com/WolfenCLI/arch-install)