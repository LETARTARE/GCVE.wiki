	Does not correctly write the English language,
	if you find any spelling or grammatical errors, feel free to correct

----------


 **Serial link**

![Start GCV](https://github.com/LETARTARE/GCV/raw/Images/19.x/serialPortConnected.png)

  * only enumerates the virtual USB ports,
  * uses '**EventDriven**' mode (asynchronous events, not polling mode),
  * connection standby time, adjustable in the options,
  * automatic opening of the last open serial port, adjustable in the options,
  * shows the states of the connection: closed, opened, connected.
  * automatically detects the connection and disconnection of the USB cable Grbl (not CH340!)
  * to send a sequence of  'gcode' lines to Grbl, GCV offers two way dialog :
	   * **anticipated** : reflects the RX buffer state (used in 'Check' mode)
	   * **simplified** : call-response (used in 'Sending' mode)  
	   
- **Axes** 
    - 4 axes X, Y, Z, Q with GrblQ >= 1.1,
    - also the use of fourth axe is now provided for _**testing**  (A, B, C choice).

	!Options GCV](https://github.com/LETARTARE/GCV/raw/Images/19.x/gcvTravelAndAxes.png)
- **Manual command (Jog)**

    ![Jog display](https://github.com/LETARTARE/GCV/raw/Images/19.x/jogLinearsDisplay.png)
	- linear axes 

	![Jog display](https://github.com/LETARTARE/GCV/raw/Images/19.x/jogRotativeDisplay.png)
	- rotative axis 

    - manual controls axes (jog) are grouped next to the display positions
    - the incremental value step manual controls is defined by a slide and a display, can be adjusted finely by keyboard keys,
    - each axes has an adjustable feed rate according to the maximum value of Grbl, can be adjusted finely by keyboard keys,
    - two minimum and maximum buttons are available for each axis,
    - each axis can be controlled from the keyboard	

	![Jog key](https://github.com/LETARTARE/GCV/raw/Images/19.x/keys6Jog.png) 
    - homing and standby new button for all axes
    - two buttons allow positions defined by the user (M1, M2)
    -  buttons Z, XY (Mag) allow to go to the preset position Mag
    - the instantaneous speed is displayed during movement,

- **Displays**

    1. ######States

        - displays the requested feed speed and the real speed provided by Grbl with 'Lcd',
        - also displays the states of the units, mode of travel, the work plan, the coordinate system in progress ...

         ![State display](https://github.com/LETARTARE/GCV/raw/Images/19.x/stateDisplay.png)
        - display coolant state and last spindle speed,
         ![State spindle](https://github.com/LETARTARE/GCV/raw/Images/19.x/stateSpindle.png)
        - display machine positions, work positions with 'Lcd'
        - on the left indicators that indicate the status of the door and the position sensors
        ![Positions display](https://github.com/LETARTARE/GCV/raw/Images/19.x/positionsDisplay.png)
		- in manual mode the **'mm'** red button toggles 'mm' <-> 'inch'
    2. ######Control emission
        - a countdown of working time to track its progress
          ![CountDown State](https://github.com/LETARTARE/GCV/raw/Images/19.x/countDownState.png)
        - a button **Scan status** gives the state of the scan status Grbl and if it is active indicates the scanning period
        - two visual provide an estimate of the total duration and the estimated time remaining 
        - a toggle button to **pause** sending gcode file at the end of the current line, will send to 'Grbl', and **resume** sending,
        - a button **...End** immediate ending allows forced to abandon the emissions controls,
   
          	![Control end](https://github.com/LETARTARE/GCV/raw/Images/19.x/controlEnd.png)
		
    3. ######Consoles ('Receive', 'File', 'Code')
        
        - *Receive*
        
            ![Receive](https://github.com/LETARTARE/GCV/raw/Images/19.x/receiveConsole.png)
           - receives all operating messages during use
          -  also allows you to send commands to Grbl by the buttons on the top right
       - *File* 
       		- *Is used nenu*
       		
       		![Load file to Edit](https://github.com/LETARTARE/GCV/raw/Images/19.x/loadFileToEdit.png)
			- *Editor*

            ![File](https://github.com/LETARTARE/GCV/raw/Images/19.x/fileConsole.png)
           - edit, save, search the text for the console 'File', 
			- with the ability to copy,
        	- delete text part,
        	- delete the selected (or all) text,
        	- print the selected (or all)
        	
       - *Code*  
	       - *Load a file*

	         ![Load file](https://github.com/LETARTARE/GCV/raw/Images/19.x/loadFile.png)
			- *Sending file*

               ![Sending](https://github.com/LETARTARE/GCV/raw/Images/19.x/sendingConsole.png)
            
              - receives at the beginning all the *numbered* lines to be sent from the file
              - during the show highlighted brand commonly issued online
              - a visual to center the course on three criteria:
					* emitted on line
					* on the treated online
					* on any line
			- *Animation 3D (Animate pressed)*
         
	           ![Animation](https://github.com/LETARTARE/GCV/raw/Images/4.x/animateFile.png)
                 - use XYZ axes
                 - regardless of the connection :
                 - when loading a file, you can read its contents in the console 'Code', which will launch the manual or automatic animation,
                 - during animation
                  - in manual mode, the selection of a line indicates its position in the 3D view  you can use the mouse to select a line of code or the navigation buttons or sliders keyboard arrows,
                    - in automatic mode (Run pressed) you can adjust the period of the animation
        
- **3D viewer**
    - Viewer3D  
    ![View 3D travel](https://github.com/LETARTARE/GCV/raw/Images/19.x/view3DTravel.png)

	   - shows the movement of the virtual tool indicating the current position XYZ 
	   - the scene may move using the mouse
	   - a help button to explain the multiple possible actions on the drawing by utilsation keyboard and mouse,
	   - you can see it or not the box limits the drawing and the Grbl travel ,
	   - selecting a virtual tool among several,
	   - different views are available by buttons,
	   - display axes oriented,
	   - display a grid in the XY plane,
	   - choice of viewing lines G0, G1.
	   - with the help of the mouse you can have an estimate of the 3D position using the button 'shift'
- **Settings Grbl**
    - settings  
        ![Settings Grbl](https://github.com/LETARTARE/GCV/raw/Images/19.x/settingsGrbl.png)
		- IMPORTANT a remark :
		**GCV uses the same unit as the unit's report Grbl**
			- If the box 'report inches' is **checked**: GCV uses inches
			- If the box 'report inches' is **unchecked**: GCV uses **millimeters**
			- Any other combination is impossible
		

- **Parameters Grbl**
    - parameters  
     ![Parameters Grbl](https://github.com/LETARTARE/GCV/raw/Images/19.x/parametersGrbl.png)
		- the table '**Parameters**' lets you choose a coordinate system 'G5N'
			- the checkbox on the left choose the values to display
				- **unchecked** -> system offset : **W** -> write to Grbl
				- **checked** -> Xw Yw Zw Tw parameters : **G5N** -> sends the command

- **Options GCV**
    - options  
        ![Options GCV](https://github.com/LETARTARE/GCV/raw/Images/19.x/optionsGCV.png)
		-  Before you do anything, you must **set** the GCV behavior
		-  For machining you must define the **origin point** of the workpiece in the Machine space
		-  Also set the period of Grbl reports in ms [30..1000]
		- Now if **program end** does not exist, GCV adds a **'M30'** after the last line of g-code
		- In this version the most unrecognized commands are commented out (...) and (M6) also
		- It is recommended not to use the increase in 3D visualization, because currently it slows down the execution speed of large files : *you have a progress bar and two estimates of duration that replace*
		- ...
		- All these options are saved at the end of session

- **Help code**
    - help code  
        ![Help code](https://github.com/LETARTARE/GCV/raw/Images/19.x/helpCode.png)
	- the blue texts are links that call your Internet browser

- **Help errors**
    - help errors
        ![Help cerrors](https://github.com/LETARTARE/GCV/raw/Images/19.x/helpErrors.png)
	- the blue texts are links that call your Internet browser
    
- **Help LinuxCnc**
    - help LinuxCnc
        ![Help LinuxCNc](https://github.com/LETARTARE/GCV/raw/Images/19.x/helpLinuxCnc.png)
	- the blue texts are links that call your Internet browser

- **Translation**
    - only French
        ![Translation](https://github.com/LETARTARE/GCV/raw/Images/4.x/translationFrench.png)
		- All texts as well as aid have been translated except the section on 'LinuxCNC'
	- You can in 'Options GCV' impose always have the text in English

