### **CALL Routines**

A CALL is a type of command that can be accessed from BASIC and running programs. ROS contains a series of built-in calls and user-defined calls (via CFG) for maximum flexibility.

**Built-In CALLS:**

Use these calls with a drive number "x" as specified, e.g., CALL DN.5.6

* AO.x - Enable auto-start program e.g., menu
* AF.x - Disable auto-start program
* WO.x - turn on write protection 
* WF.x - turn off write protection
* DN.o.n - change drive number; o=old, n=new

* LD.x.file - A special device to load and run a program. Use this with DELETE or RUN to load a program from any ramdisk.  For example, DELETE "LD.5.TELCO" would load and run Telco from ramdisk device 5.
 
**USER-Defined Calls**

Each ramdisk CRU may define up to nine user calls via the CFG program.  These calls allow the user to run the specified program via a CALL or running program.  The program must be present on the ramdisk and the custom call set up via CFG for this to work. 

     * CALL MENU - would load and run the MENU program from the ramdisk

     * You may run a program via any SAVE, LOAD, DELETE, or OPEN operation by entering the special CALL name.  For example, if you were in TI Writer and wanted to load a disk manager, you could specify the call name instead, e.g., MENU, and ROS would immediately load the program.  