This has been pestering me for too much time.  
![artifacts](https://i.imgur.com/Ai0BGSg.png)
I even switched all desktop environments and packages trying to find where the issue was so I'm reporting it here.  

***

#### Hardware
CPU: AMD Ryzen 5 2500U with Radeon Vega Mobile Gfx
Laptop: HUAWEI Matebook D 14

## Solution
Add these arguments to `/etc/default/grub`
```
GRUB_CMDLINE_LINUX="amd_iommu=on iommu=pt"
```