## Alive.
The Alive application has two functions.<br><br>
First, it checks every hour if YoloCam is still active. If YoloCam goes down for some obscure reason, it restarts the whole Raspberry Pi by rebooting.<br>In other words, it is a kind of software watchdog.<br><br>
Second, it sends you an email every day at 0:00 AM to let you know that it is still active.<br>Very useful when you need to detect YoloCam burglars in your backyard. Something the camera will rarely trigger (hopefully).<br>Obvious, this function is not available on the GPIO version of YoloCam.<br><br>
You can enable Alive by the setting `Alive = 1` is the `/mnt/WRdisk/settings.txt` file.<br>
The Alive app is just a few lines of code and is managed by the cron scheduler.<br>
```
crontab -e
```
C:\Users\Rients_PC\Documents\Incomedia\Github\Shop\YoloCam\CronYoloCam.png
