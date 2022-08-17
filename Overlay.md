## Overlay
An SD card endures only a limited number of write cycles. If you start recording movies on your SD card, it will wear out very quickly due to the constant writing.<br>Don't be surprised if your app stops working after a few months due to SD corruption.<br>See https://qengineering.eu/protect-the-raspberry-pi-4-sd-flashcard.html<br/><br/> 
:point_right:&nbsp;&nbsp;&nbsp;&nbsp;**Best to use the overlay feature on the Raspberry Pi.**<br/><br/> 
All reads are still from the SD card. All writes are redirected to RAM. You still have the same directory structure, but are now in RAM.<br/>
You'll never write a byte to your SD card again. (In theory - for the purists). Your SD card will now last for many years.<br/>
Use the menu option Performance in the Raspberry Pi Configuration to enable the overlay feature:<br/><br/>
![output image]( https://qengineering.eu/images/OverlayMotion.webp )<br/><br/>
To remove the overlay, reverse the procedure.<br/><br/>
Two remarks.<br/>
Make sure you have enough RAM for recording. Use `$free -m` to check the available space. As a rule of thumb, 1 minute of mp4 takes about 4 to 6 MB.<br/>
The program doesn't check the memory before storing a recording; it just starts. In the worst case, your app will crash. It is more likely the case with the RPi Zero 2 with its 512 MB than with an RPi 4 with 8 GB of RAM.<br/><br/>
When you **start programming, remove the overlay** beforehand! Otherwise, you will generate new code that will work fine as long as the power remains.<br/>
After a reboot, you lose all the hard work. Speaking from experience!<br/><br/>
More information on our [website](https://qengineering.eu/protect-the-raspberry-pi-4-sd-flashcard.html)<br/>

