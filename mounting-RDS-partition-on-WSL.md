This is necessary if we want to access the image data on RDS through the WSL.

1. Make sure to map the RDS network drive in windows file explorer, to follow this example, map to `Z:\\`. More info [here](https://support.microsoft.com/en-us/windows/map-a-network-drive-in-windows-10-29ce55d1-34e3-a7e2-4801-131475f9557d). 

2. Open the ubuntu bash terminal and make the directory `/mnt/z`

```bash 
$ mkdir /mnt/z
```

3. mount the network drive 

```bash
$ sudo mount -t drvfs 'Z:' /mnt/z
```

**the network drive should now be accessible through `/mnt/z`.** To trouble shoot this step, [this](https://stackoverflow.com/questions/45244306/mounting-a-windows-share-in-windows-subsystem-for-linux) forum post may be helpful.

To set this up to mount on startup, we'll need to modify[/etc/fstab](https://linuxconfig.org/how-fstab-works-introduction-to-the-etc-fstab-file-on-linux). [This](http://timlehr.com/auto-mount-samba-cifs-shares-via-fstab-on-linux/) tutorial walks through the process.





