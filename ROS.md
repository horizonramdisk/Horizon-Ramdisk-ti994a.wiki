## ROS Ramdisk Operating System

ROS is the main control program / device driver for your Horizon Ramdisk hardware. Each Horizon Ramdisk must have a proper ROS loaded into it via the CFG program for your system to access the ramdisk drives, calls, and RAMBO functions.

The current ROS feature set includes:

* Up to ten distinct ramdisk drives per CRU address
* Maximum ramdisk drive capacity of 800K (3200 sectors)
* 127 files per ramdisk (/4a disk controller standard)
* Standard floppy disk controller IO compatibility
* Up to 16 concurrently open files
* Special CALL functionality via BASIC and disk operations
* Auto-start powerup 
* RAMBO bank operator (if installed)
* User DSR installation


***
See Horizon User Operating Manual for more details

***
## Enhancement Log:
*** 

#### v8.43 (release TBD)
* Resolve PCODE issue by using direct linkage to sector read/write opcode >10
* Replaced label "$" character with "_" for later xdt compatibility.
* Note: opcode >0b is VERY specific to stock XB. See memory and GROM addresses.
* 

#### v8.42c (3.14.2020)
Changes implemented starting with version 8.32 released 29 February 2012.

* Reconciled source code to 8.14F release
* Unified ROS for all controllers
* Embedded ROS CRC to protect against file transmission/copy errors
* Increased the maximum disk size from 1600 sectors to 3200 sectors, supporting 8MB maximum
* Modified INPUT (>14) and OUTPUT (>15) and Catalog routines to mask "undefined" MYARC bits (e.g., Bit Remover)​.    
* Removed VDP interference caused by drive number tracking routines
* Removed all "I Gotcha" code​
* Enhanced ROS powerup to ensure proper page startup for UberGROM cartridges
* File allocation bug-fixes to inhibit file corruption:
        ◦ if the file exceeds current available disk space
        ◦ When the file exceeds the cluster allocation limit i.e., severely fractured files
        ◦ Cluster and disk over-run into the next formatted disk under certain conditions
* Forced assembled size to 8192 bytes to inhibit TI Floppy Controller LOAD bug​
* Fixed fractured file Deletion routine​
* Fixed SAVE and OUTPUT (>15) opcode allocation issues​
* Removed old OPA/BMS title screen code and moved CALL-related code into 2k space; necessary step to correct allocation bugs​
* Added edge-case tests to allocation and bitmap cluster routines.  Reduced some occurrences of LONG waits when cataloging an undefined drive number.  (Level 2 IO error return operates differently from level 3, causing some of these issues)​
* An offset pointer was added to the 2K section of ROS so that MENU and other programs can determine the location from which to load their characters.  MENU739C has been fixed; other MENU programs may require modification. 

*** 
#### Birdwell's DSKU Disk Utilities
Disk Utilities contains a feature to include "comments" within each program's File Descriptor Record.  This information is located in the same sector as the file status byte, which also contains the Backup Bit.

During a copy operation, DSKU copies the status bit to restore the original file's protection status as well as the original comments. This feature bypasses the ROS routines to strip away the backup bit. At present, the only way to eliminate this step is to sector edit DSKU to prevent this extra copy.

`Search for:       xxxx yyyy zzzz xxxx`

`Replace with:     1000 1000 1000 xxxx`

