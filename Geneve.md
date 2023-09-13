### Geneve 9640 computer considerations

The Geneve 9640 computer does not utilize the ROS and CFG programs nor any of the special IO routines or calls. Instead, the Geneve computer's OS manages all ramdisk IO through its common device routines.

Starting with the release of Geneve OS (MDOS) 7.30, Ramdisk formatting is no longer restricted to a single 'disk' image. A new utility, GENCFG, has been written to address limitations with previous configuration programs. 

GENCFG detects and formats the Horizon Ramdisk as one contiguous "RamHD" hard drive partition, using the same format as the MFM, SCSI, and IDE drives.  Booting from the ramdisk is achieved by creating an optional Disk partition.

MDOS 7.40 was released May 2023.  https://forums.atariage.com/topic/351079-mdos-version-740-and-utilities-released/

MDOS 7.30 was released April 2021.  https://www.9640news.com/mdos/mdos-7-30-released/

For OS development, see https://atariage.com/forums/topic/315658-geneve-os-development-discussion/
