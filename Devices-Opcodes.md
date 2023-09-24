### **File Devices and Opcodes**

The Horizon Ramdisk OS (ROS) supports the standard file IO routines as defined by Texas Instruments, with some enhancements and changes as noted below.

**Devices**

The Horizon Ramdisk uses the standard "DSKx." device name where "x" is the unique drive number.  The drive number (also referred to as unit number, see level 2) is defined by the CFG program during the formatting step.  Valid device numbers range from 5-9 and A-Z, though some programs do not recognize the latter. 

**Exercise caution if your ramdisk uses a DSKx number that is the same as that used by another device.  Disk managers and similar software may access the wrong device. This is most likely to happen with the TIPI and Myarc HFDC cards.**

***

**Level 3 opcodes/routines**

Level 3 facilitates standard read and write file IO access via records or program images.  Files are accessed using the device name, e.g., "DSK5." along with the filename.  
* \>00	Open File
* \>01	Close File
* \>02	Read record
* \>03	Write record
* \>04	Restore record number
* \>05	Load program image
* \>06	Save program image
* \>07	Delete file
* \>08	Scratch record - ROS enhancement; not supported by other controllers
* \>09	File status - all opcodes also return the status in PAB byte 8


***

**Level 2 opcodes**

Level 2 opcodes provide special access to the file and its attributes.  Direct sector and direct file IO are ignorant of record and file formatting.  _Level 2 IO requires the use of a unit number which is NOT the same value as the device number_.  Level 2 is not directly available to BASIC and its derivatives.

To compute the unit number, subtract 0x30 from the device number's ascii representation.  For example, if you wish to unprotect a file on DSK5., the ascii representation of "5" is 0x35.  Therefore, the unit number is 0x35-0x30 = 0x05. The same computation is valid for drives A-Z (upper case only).


* \>10 Direct sector read/write
* \>11 format disk - use CFG to format; opcode returns current formatted sectors only
* \>12 protect file 
* \>13 rename file
* \>14 Direct file input (block)
* \>15 Direct file output (block)

CALL Files and related level 2 opcode \>16 are not supported. ROS provides for 16 concurrent open files at all times with no impact to video/system RAM.   


***

**Special Ramdisk Opcodes**
* \>0A Load assembly program - load E/A memory image files directly with optional auto-start
* \>0B Load Basic/Xbasic program - 
* \>0C Load cartridge - requires Horizon PGRAM


***

**Buffer and PAB memory usage**

By default convention, file buffers are located in VDP RAM.  With the Horizon Ramdisk, you may specify a CPU RAM location for the buffer. To do so, set bit 1 of the opcode byte, e.g., >45 specifies a CPU buffer and the LOAD opcode. 

* The file buffer may be located in VDP RAM or CPU RAM, based on the opcode control bit.  
* The PAB must always reside in VDP RAM; ROS does not support a PAB in CPU RAM.