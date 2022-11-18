### Retrieve all device information    
Command: `lsblk`   
![Screenshot from 2022-11-18 14-55-36](https://user-images.githubusercontent.com/695022/202640338-21ec54b9-1d39-45d1-b493-979d1db842ab.png)   

Have a closer look   
![Screenshot from 2022-11-18 15-04-16](https://user-images.githubusercontent.com/695022/202641675-dca9ed61-76fc-44c0-a5ee-c808e6ef8a91.png)

> SDA - it means "SCSI Disk a" which is my internal HDD in my case. SDAx are the respective partitions.  
> SDB - it means "SCSI Disk a" which is my USB Pen drive used for boot the PC.

or 
Similar command: `sudo fdisk -l`    
![Screenshot from 2022-11-18 14-57-44](https://user-images.githubusercontent.com/695022/202640658-729b5faf-f602-46b1-8828-961a3476e180.png)

> /dev/loopx -  are virtual devices to mount image files. And they are -read only- so do not get larger or smaller than they are when created.
> Those mount points are connected to the snapd service. You will see extra loop devices added for every software you install using "snap". Libreoffice has a snap, VLC has one. 


### Manual Mount my internal HDD
`sudo mkdir /media/raihan/internalHDD`  
`sudo mount /dev/sda2 /media/raihan/internalHDD` (for devices formatted in FAT16 or FAT32)  
`sudo mount -t ntfs-3g /dev/sda2 /media/raihan/internalHDD` (for devices formatted in ntfs)  

![Screenshot from 2022-11-18 15-52-59](https://user-images.githubusercontent.com/695022/202649847-d9a58737-2c32-487d-8eef-02d8cc4d70c2.png)   


### Command for unmount drive
`sudo umount /dev/sda2` or `sudo umount /media/raihan/internalHDD`   


### Automatically Mount my internal HDD
Need to find the device partition's UUID   
Command: `blkid /dev/sda2` or `ls -l /dev/disk/by-uuid`   
![166875932579911458](https://user-images.githubusercontent.com/695022/202654542-35522573-161f-48dd-8cb4-5be6e8552090.png)   
> Alternately the UUID can be found from DISKS tool


Edit _fstab_ file   
`sudo vi /etc/fstab`  

Add the following line:   
UUID=47E5233112BCEC52 /media/raihan/internalHDD auto nosuid,nodev,nofail,x-gvfs-show 0 0




**[Credits]**  
https://kenfavors.com/code/mounting-an-external-drive-on-ubuntu-server/    
https://askubuntu.com/questions/990013/system-mounts-dev-loop0-on-snap-core-3604-and-its-100-full-where-is-it-comi   