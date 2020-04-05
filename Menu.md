### Menu Overview Placeholder

The Horizon Ramdisk allows you to specify an "auto-start" program which by default is called "MENU".   

When the MENU file is present on the _first_ ramdisk drive and the auto-start feature is enabled within CFG, the title screen will be bypassed in favor of the menu program. 

The typical menu program allows you to load programs from any device, catalogs disk drives, view text files, and create one or more menus. Some clock devices are supported.    Variants of this program expanded capabilities to include 80 column support.

***

**MENU version 7.39c**

This is the standard 40-column MENU program made available in the late 80s. Source code to the current version is not available though reverse engineering has allowed to minor tweaks and updates.  Disk drives 1-9 and A-Z may be cataloged however, the routine is based on sector IO and will not function with a device such as the TIPI. ROS8.42C and above must be paired with MENU v7.39c or better due to changes in how the character set is derived from ROS.

***

**9640 MENU**

This is an 80 column variant supporting the V9938 and F18A hardware.  Current versions allow the user to catalog any device including TIPI and hard drive devices.  Menu options files may be chained to create 'limitless' menus. Updates are released periodically and will eventually be sourced in this repository.  The program comes in two parts, MENU and MENV.

***

**Other auto-start options**

If you would like to start your own program in place of the menu, load CFG and change the first user option (MENU) to the name of your choosing and place the program on the first ramdisk drive. 

