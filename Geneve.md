### Geneve 9640 computer considerations

The Geneve 9640 computer does not utilize the ROS and CFG programs nor any of the special IO routines or calls. Instead, the Geneve computer's OS manages all ramdisk IO through its common device routines.

Together with Geneve OS (MDOS) version 7.45, Horizon Ramdisk formatting is no longer restricted to a single 'disk' image. A new utility, GENCFG, replaces the old FORM and FORM3MEG utilities.

GENCFG detects and formats the Horizon Ramdisk as one contiguous "RamHD" hard drive partition, using the same file system as the MFM, SCSI, and IDE drives.  Booting from the ramdisk is achieved by creating an optional Disk partition.

For the most current OS release and development discussion, please refer to https://forums.atariage.com/topic/315658-geneve-os-development-discussion/
