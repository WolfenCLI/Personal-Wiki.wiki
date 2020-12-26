This line in `/etc/default/grub`:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet idle=nomwait acpi_backlight=vendor processor.max_cstate=5"
```

And run
```
sudo grub-mkconfig -o /boot/grub/grub.cfg

# OR FOR NON-ARCH

sudo update-grub
```

Good reference: https://unix.stackexchange.com/questions/526162/random-freezes-with-amd-ryzen-on-linux