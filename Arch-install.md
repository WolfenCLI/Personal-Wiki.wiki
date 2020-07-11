These are my notes on how I personally like to install my own Arch setup. I use a tiling Window Manager and have my own dotfiles.  
For the Ansible installation, you need to first manually do the setup and then use a second PC to run the Ansible playbook.  
This guide mostly follows the [official wiki's guide](https://wiki.archlinux.org/index.php/Installation_guide).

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
I'm gonna assume Arch is going to be the only operating system on the hard drive, if not you will have to skip re-creating a whole partition table and edit the current one you have.  
List all drives:
```bash
fdisk -l
```
Note the one you want to install Arch to (`/dev/sda` for example, without any number at the end).  
My setup will use the following partitions:  
| Mount Point | Partition | Type                 | File System | Suggested Size |
|-------------|-----------|----------------------|-------------|----------------|
| /efi        | /dev/sda1 | EFI System Partition | FAT32       | 260 MiB        |
| /           | /dev/sda2 | Linux x86-64 root    | btrfs       | 23-32 GiB      |
| [SWAP]      | /dev/sda3 | Linux Swap           |             | > 512 MiB      |
| /home       | /dev/sda4 | Linux /home          | EXT4        | The rest       |

# Install
TODO

# Ansible
TODO