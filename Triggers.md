## Trigger
A trigger warns you when a particular object is detected. There are three types of triggers.
- An email trigger that sends you an email.
- A recording trigger that starts a recording.
- A GPIO trigger sets a GPIO output pin high (or low).

The first two are available in the email version, the latter only on the GPIO YoloCam.<br/>
Different triggers can be combined. <br/><br/>
The trigger files are always stored in the /mnt/WRdisk folder, the only folder that is writable when the overlay is active.<br/><br/>
![output image](https://qengineering.eu/images/WRdiskYoloCam.png)
<br/>

### Recording trigger
Recoding triggers are listed in the comma separated `TrigRec.csv` file.<br/>
The file has the following structure.<br/>
| Label | Probability | Move |Area|
| ----  | ----------- | ---- | -- |

**Label**<br/>&nbsp;&nbsp;&nbsp;&nbsp;One of 80 different objects to detect. For example 'car' or 'horse'. Upper or lower case doesn't matter.<br/>
**Probability**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The probability indicates how well the object is recognized. The lower this number, the more likely a mistake occurs, for instance, a car instead of a truck.<br/>
**Move**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Indicates the movement of the object. The parameter allows you to filter out static objects, for example, parked cars. Zero (0) disables the parameter.<br/>
**Area**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Represents the ratio of the area of the recognized object to the entire image. Very small objects of a few pixels can be filtered out in this way.<br/><br/>
An example
```
person , 50 , 10.5 , 0.5  
car    , 50 , 20.0 , 0.8   
bicycle, 50 , 5.5 , 0.5 
```
A recording starts when a person or a car or a bicycle are recognized in the camera scene. They all have to above 50% probability.<br/>
A person has to move 10.5%, a car 20.0% and the bicycle only 5.5%. These figures are found by trial and error.<br/> 
A person needs to occupy 0.5% of the scene (640 x 480 x 0.005 = 1536 pixels). Smaller areas are too unreliable.<br/>
A car needs to be 0.8% before its been detected. And a bicycle Inline $$\(\sqrt{3x-1}+(1+x)^2\)$$



### Email trigger
The csv file for the email has the following structure.<br/>
| Label | Probability | Move |Area|Prio |
| ----  | ----------- | ---- | -- | --- |

**Prio**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Prioritize the events. A higher priority event can still send an email even if sending is blocked by a lower priority trigger. Remember, once an email is sent, there is a brief time before a second email can be sent, set by the setting _no_sec_mail_. So, this blocking mechanism is now governed by the priority scheme.<br/><br/>

### GPIO trigger
The csv file for the GPIO has the following structure.<br/>
| Label | Probability | Move |Area|Delay|Prolong|Pin|Inv|
| ----  | ----------- | ---- | -- | --- | ----- | --- | --- |

## COCO labels
All detectable objects:
<HTML>
<BODY TEXT="#000000">
<TABLE FRAME=VOID CELLSPACING=0 COLS=10 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=86 HEIGHT=17 ALIGN=LEFT>person</TD>
			<TD WIDTH=86 ALIGN=LEFT> bicycle</TD>
			<TD WIDTH=86 ALIGN=LEFT> car</TD>
			<TD WIDTH=86 ALIGN=LEFT> motorcycle</TD>
			<TD WIDTH=86 ALIGN=LEFT> airplane</TD>
			<TD WIDTH=86 ALIGN=LEFT> bus</TD>
			<TD WIDTH=86 ALIGN=LEFT> train</TD>
			<TD WIDTH=86 ALIGN=LEFT> truck</TD>
			<TD WIDTH=86 ALIGN=LEFT> boat</TD>
			<TD WIDTH=86 ALIGN=LEFT> traffic light</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>fire hydrant</TD>
			<TD ALIGN=LEFT> stop sign</TD>
			<TD ALIGN=LEFT> parking meter</TD>
			<TD ALIGN=LEFT> bench</TD>
			<TD ALIGN=LEFT> bird</TD>
			<TD ALIGN=LEFT> cat</TD>
			<TD ALIGN=LEFT> dog</TD>
			<TD ALIGN=LEFT> horse</TD>
			<TD ALIGN=LEFT> sheep</TD>
			<TD ALIGN=LEFT> cow</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>elephant</TD>
			<TD ALIGN=LEFT> bear</TD>
			<TD ALIGN=LEFT> zebra</TD>
			<TD ALIGN=LEFT> giraffe</TD>
			<TD ALIGN=LEFT> backpack</TD>
			<TD ALIGN=LEFT> umbrella</TD>
			<TD ALIGN=LEFT> handbag</TD>
			<TD ALIGN=LEFT> tie</TD>
			<TD ALIGN=LEFT> suitcase</TD>
			<TD ALIGN=LEFT> frisbee</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>skis</TD>
			<TD ALIGN=LEFT> snowboard</TD>
			<TD ALIGN=LEFT> sports ball</TD>
			<TD ALIGN=LEFT> kite</TD>
			<TD ALIGN=LEFT> baseball bat</TD>
			<TD ALIGN=LEFT> baseball glove</TD>
			<TD ALIGN=LEFT> skateboard</TD>
			<TD ALIGN=LEFT> surfboard</TD>
			<TD ALIGN=LEFT>tennis racket</TD>
			<TD ALIGN=LEFT> bottle</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> wine glass</TD>
			<TD ALIGN=LEFT> cup</TD>
			<TD ALIGN=LEFT> fork</TD>
			<TD ALIGN=LEFT> knife</TD>
			<TD ALIGN=LEFT> spoon</TD>
			<TD ALIGN=LEFT> bowl</TD>
			<TD ALIGN=LEFT> banana</TD>
			<TD ALIGN=LEFT> apple</TD>
			<TD ALIGN=LEFT>tennis racket</TD>
			<TD ALIGN=LEFT> bottle</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> broccoli</TD>
			<TD ALIGN=LEFT> carrot</TD>
			<TD ALIGN=LEFT> hot dog</TD>
			<TD ALIGN=LEFT> pizza</TD>
			<TD ALIGN=LEFT> donut</TD>
			<TD ALIGN=LEFT> cake</TD>
			<TD ALIGN=LEFT> chair</TD>
			<TD ALIGN=LEFT> couch</TD>
			<TD ALIGN=LEFT>potted plant</TD>
			<TD ALIGN=LEFT> bed</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> dining table</TD>
			<TD ALIGN=LEFT> toilet</TD>
			<TD ALIGN=LEFT> tv</TD>
			<TD ALIGN=LEFT> laptop</TD>
			<TD ALIGN=LEFT> mouse</TD>
			<TD ALIGN=LEFT> remote</TD>
			<TD ALIGN=LEFT> keyboard</TD>
			<TD ALIGN=LEFT> cell phone</TD>
			<TD ALIGN=LEFT>microwave</TD>
			<TD ALIGN=LEFT> oven</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> toaster</TD>
			<TD ALIGN=LEFT> sink</TD>
			<TD ALIGN=LEFT> refrigerator</TD>
			<TD ALIGN=LEFT> book</TD>
			<TD ALIGN=LEFT> clock</TD>
			<TD ALIGN=LEFT> vase</TD>
			<TD ALIGN=LEFT> scissors</TD>
			<TD ALIGN=LEFT> teddy bear</TD>
			<TD ALIGN=LEFT>hair drier</TD>
			<TD ALIGN=LEFT> toothbrush</TD>
		</TR>
	</TBODY>
</TABLE>
</BODY>

</HTML>
