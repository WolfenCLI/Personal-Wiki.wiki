This line in `/etc/default/grub`:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet idle=nomwait acpi_backlight=vendor"
```

And run
```
sudo grub-mkconfig -o /boot/grub/grub.cfg`

# OR FOR NON-ARCH

sudo update-grub
```