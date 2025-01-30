The CFG program is a standard Editor/Assembler option 5 program.  As of version 8.42c it comes in two parts (CFG1 and CFG2).  Run CFG by loading it from the device, e.g., DSK1.CFG1 or TIPI.CFG1. 

You may use the included Extended BASIC loader, an Editor Assembler cartridge, or your favorite program loader.

***

# **Peripheral Detection Screen**

Upon loading, CFG will display a list of detected peripheral cards.  Horizon Ramdisks will display their total size, space allocated to formatted ramdisks, and available RAMBO space.

If a ramdisk is not properly detected, please be sure the on/off switch is in the ON position.  Also make sure that each card is configured with a unique CRU address that does not conflict with any other card in the system

Press a key to configure your ramdisk(s) or press FCTN =  (QUIT) to exit the program.

***

# **Configuration Screen**

### **(N)ext ramdisk device**

If you have more than one ramdisk defined, i.e., more than one CRU address, you may press "N"ext to change to its configuration and drive options.  The current ramdisk will be displayed at the top of the screen. _When installing ramdisks it is important to know which device corresponds to which CRU, otherwise you risk formatting/changing the wrong device!_

Configuration options are only displayed for a ram drive when a valid ROS is loaded.  

### **(L)oad ROS**

The Ramdisk Operating system (ROS) must be loaded first.  Specify the device and ROS file location, e.g., DSK1.ROS842C. If successful, ROS will inform you whether or not the CRC error detection value was valid or if no CRC was found.  Only the distribution ROS will contain a CRC.  Once loaded you may continue with the configuration. 

### **(E)dit the configuration**

Edit the special calls, colors, and powerup associated the selected ramdisk/CRU. 

* The first call corresponds to the auto-start option which is enabled when POWERUP is ON.  Each call may be a maximum length of 5 characters; you must ensure the length value matches the name length.  The file associated with this CALL must reside on the first formatted ramdisk drive.

* Color foreground/background values correspond to standard TI colors 1-16 as found in BASIC and other reference material. 

* Enable Powerup auto-start by typing "Y".  

* Press FCTN-9 to stop editing at any time. 


### **(D)isk Formatting**

The maximum disk size is 3200 sectors (800K).  Up to 10 ramdisks may be formatted using numbers 1-9 and letters A-Z.  

* It is recommended that you format your first ramdisk as "5" to avoid conflicts with floppy controller devices. (If you use a ramdisk with a TIPI card, there are additional caveats for file management operations.)

* If you attempt to reformat or delete an existing ramdisk, you will be prompted to confirm the action.  

* The ramdisk is ready for use - no need to format via a separate disk manager

* Disks may be deleted or reformatted from this screen. 

* WARNING: Removing a disk from the middle of the list forces a reset of all drives.

Once all drives are formatted you may return to the configuration screen by pressing FCTN-9.  

### **(U)ser DSR**

Use this option to load a user-defined DSR.  Only available with the RAMBO hardware option.

### **(F)ont character set**

ROS contains a built-in character set (characters 32-126) for use with programs like MENU.  Load your own character set, typically via CHARA1 files.  

### **(S)ave ROS to disk**

You may save the loaded ROS to disk for later restoration.  The only 'merit' to doing so is to restore the custom CALLs and screen/font selections.  In most cases, it is recommended to reload the pristine distribution ROS.  Specify the device and ROS file location, e.g., DSK1.MYROS to save.


***

_**See the Horizon Operating Manual for more detailed explanations for the CFG program options **_

***
## Enhancement Log:
*** 

#### 8.42f (25 January 2025)
* Corrected inadverent enabling of CRU >1600 when Geneve detected
* Updated all "$" labels to "_" for xas99 compatibility
* Transparent color inhibited. Same fore/back color inhibited.
* Rewrote SAMS detection with non-destructive routine. Previous routine crashed CFG if the memory map was not the powerup default.
* RAMBO available RAM calculation and memory map routine have been corrected. Older versions of CFG improperly calculate available RAMBO space, and generate a flawed pagelist which can lead to disk corruption.  RAMBO users should not use earlier 8.3x or 8.4x versions.

#### CFG 8.42 (3.14.2020)
High level review of changes, starting with version 8.32 released 29 February 2012.
* Reconciled source code to 8.14F release as a starting point for modifications (2012)
* Warnings and confirmations prior to executing the Format and Delete actions
* Embedded CRC check and validation
* Enhanced device detection to include additional devices such as the TIPI peripheral and Classic99 emulation.
* Save and restore user-defined CALLS, colors, and powerup on/off flag during the ROS load process.  
* Corrected FONT loader hard-coded address. MENU modification required.
In MENU 7.39, replace  0201 5808 [li r1,5808]  with  c060 5804  [mov @5804,r1] 
* Added GPIB IEEE-488, Myarc Personality Card, Thermal printer
* Added TIPI, HSGPL, AVPC, Speech, EVPC, BwG, GRAM 1.1, Corcomp Memory, Foundation
* Clear status register and V9938 registers
* Corrected RAMBO allocation calculations and page limits
* Increased buffer capacity for ROS LOOAD process
* Enforce ROS size 8192 due to TI Floppy Controller LOAD opcode error
* Detect Classic99 and Geneve (because we can!)



