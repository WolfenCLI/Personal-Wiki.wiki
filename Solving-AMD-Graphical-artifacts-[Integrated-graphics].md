This has been pestering me for too much time.  

![artifacts](https://i.imgur.com/Ai0BGSg.png)

I even switched all desktop environments and packages trying to find where the issue was so I'm reporting it here.  

***

#### Hardware
CPU: AMD Ryzen 5 2500U with Radeon Vega Mobile Gfx  
Laptop: HUAWEI Matebook D 14

## Solution
Adding `amd_iommu=on iommu=pt` as Kernel parameters at boot
### GRUB
Add these arguments to `/etc/default/grub`
```
GRUB_CMDLINE_LINUX="amd_iommu=on iommu=pt"
```

Then run `sudo update-grub`

### Systemd-boot (Solus, ...)
Mount the boot partition if its not already mounted (Solus ancrypted installation doesn't do that)
```
mount /dev/sda1 /boot  # substitute sda1 with whatever the boot partition it
```
Backup your current latest file in `/boot/loader/entries/` and then edit it adding this at the end of the options line:
```
amd_iommu=on iommu=pt
```