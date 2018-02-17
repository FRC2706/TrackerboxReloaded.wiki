Step 1: Make a directory

`mkdir /home/pi/TrackerboxReloaded/imagedump/`

Step 2: Mount stuff

`sudo mount /dev/sda1 /home/pi/TrackerboxReloaded/imagedump/`

Step 3: Backup fstab

`sudo cp /etc/fstab /etc/fstab.backup`

Step 4: Edit fstab

`sudo nano /etc/fstab`

Step 5: Type stuff in fstab

Type this onto the next available line: `/dev/sda1 /home/pi/TrackerboxReloaded/imagedump auto nofail,sync,auto,nowait 0 0`

Step 6: Reboot

`sudo reboot`

Step 7: Celebrate

Good job 👍 