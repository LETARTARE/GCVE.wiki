_Welcome to the GCV wiki!  Please feel free to modify these pages to help keep GCV up-to-date!_

**All texts have been translated by 'GOOGLE'.**

###About GCV

GCV (Grbl Controller Visualizer) is a free, open source for controlling the motion of machines that move through **[Grbl](https://github.com/grbl/grbl)**

GCV is a 3D extension of GrblController-3.6.1 by **[Zapmaker](https://github.com/zapmaker/GrblHoming)**.
There is an intermediary version **[GCV-3.6.1-T4](https://github.com/LETARTARE/GrblHominng)**   
Since August 2014, '*Zapmaker*' meets no message, I think it has disappeared.  
Also, I want to ***honor him*** through this new version, which would not exist without him.  
I also want to mention **[Kosme](https://github.com/kosme/GrblHoming)** which was at the origin of GrblController.

GCV was rewritten 80%. It still uses  

- the [**Qt framework**](https://www.qt.io/download-open-source/#section-2) (**5.5.0**),  
- the library [**QGlViewer**](http://libqglviewer.com/) (**2.63**) based on Qt for 3D visualization,  

but the software release is currently only for **Win32**.
#### *Anyone who can work on another system is welcome*.
  - global view after connection to Grbl
 
    ![GCV-4.2](https://github.com/LETARTARE/GCV/raw/Images/4.x/GCV-qt5-win32.png)
    
He currently works only since the version **Grbl 0.9i ...**.  
Because GCV **uses line numbers** and the **real feed rate** provided by Grbl,
it is **strongly recommended** to compile Grbl with two options file 'config.h' :

    #define USE_LINE_NUMBERS (line 116)
    #define REPORT_REALTIME_RATE (line 121)
    
- If you do not set *REPORT\_REALTIME\_RATE* you will see the requested speed from code but not the instantaneous speed,

  ![Start GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/useRealSpeedRate.png)

- If you do not set *USE\_LINE\_NUMBERS* you will not see the movements executed lines of code in the console 'Code' and will only see the lines emitted in the console 'Code'.
  ![Start GCV](https://github.com/LETARTARE/GCV/raw/Images/4.x/useLineNumber.png )

