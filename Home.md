_Welcome to the GCVE wiki!  Please feel free to modify these pages to help keep GCVE up-to-date!_

**All texts have been translated by 'GOOGLE'.**

### About GCVE 21.xx

GCVE (Grbl Controller Visualizer Extended) is a free, open source for controlling the motion of machines that move through **[Grbl](https://github.com/grbl/grbl)**

GCVE is a 3D extension of GrblController-3.6.1 by **[Zapmaker](https://github.com/zapmaker/GrblHoming)**.
There is an very very old version **[GCV-3.6.1-T4](https://github.com/LETARTARE/GrblHoming/tree/Letartare/GCV-3.6.1-T4)**   
Since August 2014, '*Zapmaker*' meets no message, I think it has disappeared.  
Also, I want to ***honor him*** through this new version, which would not exist without him.  
I also want to mention **[Kosme](https://github.com/kosme/GrblHoming)** which was at the origin of GrblController.

GCVE was rewritten 95%. It still uses  

- the [**Qt framework**](https://www.qt.io/download-open-source/#section-2) (**5.15.2**),  
	and incorporated into Gcve :
	- the library [**QGlViewer**](http://libqglviewer.com/) (**2.7.2**) based on Qt for 3D visualization,
	- the library [**Log4qt**](https://github.com/MEONMedical/Log4Qt) (**1.5.0**) based on Qt for logs,  
	- the modified library [**QExtSerialPort**](https://github.com/LETARTARE/qextserialport) (**1.2rc**) based on Qt for the serial link,  

the software release is currently for **Win32 (Vista)** , **Win64 (Win7)** and for **Linux64 (Opensuse-Leap-42.3, Leap-15.1)**.
#### *Anyone who can work on another system is welcome*.

  - global view (Gcv-19.11) after connection to GrblQ with Q = 'A'

	![GCV-19.05](https://raw.githubusercontent.com/LETARTARE/GCV/Images/19.x/afterConnecting.png)

  - and the begin color log in an external console
 
	![GCV-19.05](https://raw.githubusercontent.com/LETARTARE/GCV/Images/19.x/externalLogColorBegin.png)
    
He currently works only since the version **Grbl 1.1 ...**.  