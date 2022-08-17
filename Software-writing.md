## Software writing.
The software of the YoloCam is in pure C++. All sources are available, so you can modify the application to your own needs if you like.
Only the `libYoloCamRpi.so` with its detection of the 80 COCO labels is write protected. In other words, you can not change the software to detect other objects. In the near future an additional extension will make this possible.
A few tips.
- Before writing any software disable the **Alive** function. It is done by setting `Alive = 0` in the `/mnt/WRdisk/settings.txt` file.<br>Otherwise your Raspberry Pi will automatically reboot every hour since Alive is missing a working YoloCam.
- Remove the overlay, if set. With the overlay function active, all your hard work is lost after a reboot.
- Expand the swap memory to 2 GB. The application need a lot of memory to compile (4 GB minimal). 

```
sudo nano /etc/dphys-swapfile
sudo /etc/init.d/dphys-swapfile stop
sudo /etc/init.d/dphys-swapfile start
```

Swap2048.png