Welcome to the hyper-v-setup-guide-win-10-pro wiki!

**Pre-requisites** 
* As it Windows 10 Pro edition 64 bit .Hyper-V is not compatible on Windows 10 Home Edition Pack.
* Minimum 4GB RAM

**1.  Pre-configurations**
   * First , check for if the Virtualization is enabled in the host OS.
         Task Manager -> CPU
![](C:\Users\Emerio\Documents\Hyper-V\images\snap_1_virtualization_enabled)
![](https://user-images.githubusercontent.com/15665941/30595960-edb4b0d6-9d7c-11e7-8349-64a21feb42ba.JPG)
   *  If virtualization is disabled , it can be enabled with System BIOS mode as the software has BIOS-level Hardware           
      Virtualization support with minimum 4GB RAM.
	
		___In BIOS screen , Security -> Virtualization = Enabled___
 ![](C:\Users\Emerio\Documents\Hyper-V\images\snap_2_enable_virtualization.jpg)

*  Ensure the Hyper-V feature is checked .
Search -> Turn the windows feature on -> Check Hyper-V options and Reboot the machine.
![](C:\Users\Emerio\Documents\Hyper-V\images\snap_3_hyper_v_feature_enable.jpg)

