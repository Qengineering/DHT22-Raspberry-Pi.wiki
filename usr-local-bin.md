## /usr/local/bin
![output image]( https://qengineering.eu/images/UsrLocalBinYoloCam.png )<br/><br/>
The programs found at `/usr/local/bin`
| Program | Description |
| ------- | ----------- |
| Alive | The software watchdog. |
| gdrive | Google Drive command line tool. (not at GPIO) |
| Google.sh | Script for uploading and removing recordings. (not at GPIO)  |   
| MkRecDir.sh | Makes the recordings folder. (not at GPIO) |
| opencv_ | OpenCV executables (don't remove). |
| setup_vars_opencv4.sh | OpenCV script (don't remove). |
| StartCam.sh | Start script, see [auto start](https://github.com/Qengineering/RPiMotionCam/wiki/Auto-start#auto-start). |
| YoloCamRpi | The YoloCam application. |

### Google.sh
```
#!/bin/sh

# wait 3 Sec to stop the recorder
sleep 3
# copy the file
gdrive upload $1
# see if we need to delete the original
if [ $2 -eq 1 ]; then
    rm $1
fi
```
### MkRecDir.sh
```
#!/bin/sh
if [ ! -e $1 ]; then
    sudo mkdir -p $1
    sudo chown -R www-data:www-data $1
    sudo chmod -R a+rwx $1
fi
```
### StartCam.sh
```
#!/bin/sh
sleep 10
YoloCamRpi
```