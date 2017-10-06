Welcome to the hyper-v-setup-guide-win-10-pro wiki!

**Pre-requisites with host machine** 
* Windows 10 Pro edition 64 bit .Hyper-V is not compatible on Windows 10 Home Edition Pack.
* Minimum 4GB RAM 

**1.  Pre-configurations**
   * First , check for if the Virtualization is enabled in the host OS.
         Task Manager -> CPU

![Windows 10 Birtualization](https://user-images.githubusercontent.com/15665941/30595960-edb4b0d6-9d7c-11e7-8349-64a21feb42ba.JPG)
   *  If virtualization is disabled , it can be enabled with System BIOS mode as the software has BIOS-level Hardware           
      Virtualization support with minimum 4GB RAM.
	
		___In BIOS screen , Security -> Virtualization = Enabled___
![](https://user-images.githubusercontent.com/15665941/30595973-f3254468-9d7c-11e7-84d2-f45b9ca7e7f1.jpg)

*  Ensure the Hyper-V feature is checked .
Search -> Turn the windows feature on -> Check Hyper-V options and Reboot the machine.
![](https://user-images.githubusercontent.com/15665941/30595980-f92574a0-9d7c-11e7-8c6b-f435da06ddc2.JPG)

