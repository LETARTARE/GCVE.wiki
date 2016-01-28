<<<<<<< .mine
- **Serial link**
    
    ![Start GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/serialPortOpened.png)
  
  * only enumerates the virtual USB ports,
  * uses '**EventDriven**' mode (asynchronous events, not polling mode),
  * connection standby time, adjustable in the options,
  * automatic opening of the last open serial port, adjustable in the options,
  * shows the states of the connection: closed, opened, connected. 
  * to send a sequence of  'gcode' lines to Grbl, GCV offers two way dialog :
	   * **anticipation** : reflects the RX buffer state (used in 'Check' mode)
	   * **simple** : call-response (used in 'Sending' mode)  
	   
- **Axes** 
    - 3 axes X, Y, Z with Grbl 0.9i and 0.9j,
    - also the use of four axes is now provided for _**testing**_  (A, B, C, U, V, W choice).

	![Fourth axis](https://github.com/LETARTARE/GCV/raw/Images/4.x/fourthAxe.png)
- **Manual command (Jog)**

    ![Jog display](https://github.com/LETARTARE/GCV/raw/Images/4.x/jog3Display.png)

    - manual controls axes (jog) are grouped next to the display positions
    - the incremental value step manual controls is defined by a slide and a display, can be adjusted finely by keyboard keys,
    - each axes has an adjustable feed rate according to the maximum value of Grbl, can be adjusted finely by keyboard keys,
    - two minimum and maximum buttons are available for each axis,
    - homing and standby new button for all axes,
    - four buttons allow positions defined by the user (H1, H2, C1, C2)
    - the instantaneous speed is displayed during movement,
- **Displays**
    
    1. ######States          
        - displays the requested feed speed and the real speed provided by Grbl with 'Lcd',  
        - also displays the states of the units, mode of travel, the work plan, the coordinate system in progress ...  
         ![State display](https://github.com/LETARTARE/GCV/raw/Images/4.x/stateDisplay.png)  
        - display coolant state and last spindle speed,  
         ![State spindle](https://github.com/LETARTARE/GCV/raw/Images/4.x/stateSpindle.png)  
        - display machine positions, work positions with 'Lcd'  
        ![Positions display](https://github.com/LETARTARE/GCV/raw/Images/4.x/positionsDisplay.png)  
    2. ######Control emission
        - a countdown of working time to track its progress  
        - a button **Scan status** gives the state of the scan status Grbl and if it is active indicates the scanning period
      - a toggle button to **pause** sending gcode file at the end of the current line, will send to 'Grbl', and **resume** sending,  
       - a button **...End** immediate ending allows forced to abandon the emissions controls,  
       
            ![Control end](https://github.com/LETARTARE/GCV/raw/Images/4.x/controlEnd.png)  
    3. ######Consoles ('Receive', 'Sending', 'File')
        - with the ability to copy,
        - delete text part,
        - delete the selected (or all) text,
        - print the selected (or all) text
        
        - *Receive*  
            ![Receive](https://github.com/LETARTARE/GCV/raw/Images/4.x/receiveConsole.png)  
           - receives all operating messages during use and especially displays lines executed by Grbl when sending file  
          -  also allows you to send commands to Grbl by the buttons on the top right  
      - *Sending*  
            ![Sending](https://github.com/LETARTARE/GCV/raw/Images/4.x/sendingConsole.png)  
            - **Sending file**
              - receives at the beginning all the *numbered* lines to be sent from the file 
              - during the show highlighted brand commonly issued online
           - **Animation 3D** (Animate pressed) 
                 - use XYZ axes
                 - regardless of the connection :
                 - when loading a file, you can read its contents in the console 'Sending', which will launch the manual or automatic animation,
                 - during animation  
                  - in manual mode, the selection of a line indicates its position in the 3D view  you can use the mouse to select a line of code or the navigation buttons or sliders keyboard arrows,
                    - in automatic mode (Run pressed) you can adjust the period of the animation
        - *File*  
            ![File](https://github.com/LETARTARE/GCV/raw/Images/4.x/fileConsole.png)  
            edit, save, search the text for the console 'File'  
- **3D viewer**
    - Viewer3D  
    ![View 3D travel](https://github.com/LETARTARE/GCV/raw/Images/4.x/view3DTravel.png)
	   - shows the movement of the virtual tool indicating the current position XYZ 
	   - the scene may move using the mouse
	   - a help button to explain the multiple possible actions on the drawing by utilsation keyboard and mouse,
	   - you can see it or not the box limits the drawing and the Grbl travel ,
	   - selecting a virtual tool among several,
	   - different views are available by buttons,
	   - display axes oriented,
	   - display a grid in the XY plane,
	   - choice of deleting lines G0, G1.
- **Settings Grbl**
    - settings  
        ![Settings Grbl](https://github.com/LETARTARE/GCV/raw/Images/4.x/settingsGrbl.png)

- **Parameters Grbl**
    - parameters  
     ![Parameters Grbl](https://github.com/LETARTARE/GCV/raw/Images/4.x/parametersGrbl.png)

- **Options GCV**
    - options  
        ![Options GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/optionsGCV.png)

- **Help code**
    - help code  
        ![Help code](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpCode.png)

- **Help errors**
    - help errors  
        ![Help cerrors](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpErrors.png)
    
- **Help LinuxCnc**
    - help LinuxCnc  
        ![Help LinuxCNc](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpLinuxCnc.png)

- **Translation**
    - only French  
        ![Translation](https://github.com/LETARTARE/GCV/raw/Images/4.x/translationFrench.png)||||||| .r0
=======
- **Serial link**
    
    ![Start GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/serialPortOpened.png)
  
  * only enumerates the virtual USB ports,
  * uses '**EventDriven**' mode (asynchronous events, not polling mode),
  * connection standby time, adjustable in the options,
  * automatic opening of the last open serial port, adjustable in the options,
  * shows the states of the connection: closed, opened, connected. 
  * to send a sequence of  'gcode' lines to Grbl, GCV offers two way dialog :
	   * **anticipation** : reflects the RX buffer state (used in 'Check' mode)
	   * **simple** : call-response (used in 'Sending' mode)  
	   
- **Axes** 
    - 3 axes X, Y, Z with Grbl >= 1.0,
    - also the use of four axes is now provided for _**testing**_  (A, B, C, U, V, W choice).

	![Fourth axis](https://github.com/LETARTARE/GCV/raw/Images/4.x/fourthAxe.png)
- **Manual command (Jog)**

    ![Jog display](https://github.com/LETARTARE/GCV/raw/Images/4.x/jogDisplay.png)

    - manual controls axes (jog) are grouped next to the display positions
    - the incremental value step manual controls is defined by a slide and a display, can be adjusted finely by keyboard keys,
    - each axes has an adjustable feed rate according to the maximum value of Grbl, can be adjusted finely by keyboard keys,
    - two minimum and maximum buttons are available for each axis,
    - homing and standby new button for all axes,
    - four buttons allow positions defined by the user (H1, H2, C1, C2)
    - the instantaneous speed is displayed during movement,
- **Displays**
    
    1. ######States          
        - displays the requested feed speed and the real speed provided by Grbl with 'Lcd',  
        - also displays the states of the units, mode of travel, the work plan, the coordinate system in progress ...  
         ![State display](https://github.com/LETARTARE/GCV/raw/Images/4.x/stateDisplay.png)  
        - display coolant state and last spindle speed,  
         ![State spindle](https://github.com/LETARTARE/GCV/raw/Images/4.x/stateSpindle.png)  
        - display machine positions, work positions with 'Lcd'  
        ![Positions display](https://github.com/LETARTARE/GCV/raw/Images/4.x/positionsDisplay.png)  
    2. ######Control emission
        - a countdown of working time to track its progress  
        - a button **Scan status** gives the state of the scan status Grbl and if it is active indicates the scanning period
      - a toggle button to **pause** sending gcode file at the end of the current line, will send to 'Grbl', and **resume** sending,  
       - a button **...End** immediate ending allows forced to abandon the emissions controls,  
       
            ![Control end](https://github.com/LETARTARE/GCV/raw/Images/4.x/controlEnd.png)  
    3. ######Consoles ('Receive', 'Sending', 'File')
        - with the ability to copy,
        - delete text part,
        - delete the selected (or all) text,
        - print the selected (or all) text
        
        - *Receive*  
            ![Receive](https://github.com/LETARTARE/GCV/raw/Images/4.x/receiveConsole.png)  
           - receives all operating messages during use and especially displays lines executed by Grbl when sending file  
          -  also allows you to send commands to Grbl by the buttons on the top right  
      - *Sending*  
            ![Sending](https://github.com/LETARTARE/GCV/raw/Images/4.x/sendingConsole.png)  
            - **Sending file**
              - receives at the beginning all the *numbered* lines to be sent from the file 
              - during the show highlighted brand commonly issued online
           - **Animation 3D** (Animate pressed) 
                 - use XYZ axes
                 - regardless of the connection :
                 - when loading a file, you can read its contents in the console 'Sending', which will launch the manual or automatic animation,
                 - during animation  
                  - in manual mode, the selection of a line indicates its position in the 3D view  you can use the mouse to select a line of code or the navigation buttons or sliders keyboard arrows,
                    - in automatic mode (Run pressed) you can adjust the period of the animation
        - *File*  
            ![File](https://github.com/LETARTARE/GCV/raw/Images/4.x/fileConsole.png)  
            edit, save, search the text for the console 'File'  
- **3D viewer**
    - Viewer3D  
    ![View 3D travel](https://github.com/LETARTARE/GCV/raw/Images/4.x/view3DTravel.png)
	   - shows the movement of the virtual tool indicating the current position XYZ 
	   - the scene may move using the mouse
	   - a help button to explain the multiple possible actions on the drawing by utilsation keyboard and mouse,
	   - you can see it or not the box limits the drawing and the Grbl travel ,
	   - selecting a virtual tool among several,
	   - different views are available by buttons,
	   - display axes oriented,
	   - display a grid in the XY plane,
	   - choice of deleting lines G0, G1.
- **Settings Grbl**
    - settings  
        ![Settings Grbl](https://github.com/LETARTARE/GCV/raw/Images/4.x/settingsGrbl.png)

- **Parameters Grbl**
    - parameters  
     ![Parameters Grbl](https://github.com/LETARTARE/GCV/raw/Images/4.x/parametersGrbl.png)

- **Options GCV**
    - options  
        ![Options GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/optionsGCV.png)

- **Help code**
    - help code  
        ![Help code](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpCode.png)

- **Help errors**
    - help errors  
        ![Help cerrors](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpErrors.png)
    
- **Help LinuxCnc**
    - help LinuxCnc  
        ![Help LinuxCNc](https://github.com/LETARTARE/GCV/raw/Images/4.x/helpLinuxCnc.png)

- **Translation**
    - only French  
        ![Translation](https://github.com/LETARTARE/GCV/raw/Images/4.x/translationFrench.png)>>>>>>> .r25
