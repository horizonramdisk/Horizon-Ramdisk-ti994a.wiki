### Geneve 9640 computer considerations

The Geneve 9640 computer does not utilize the ROS and CFG programs nor any of the special IO routines or calls. Instead, the Geneve computer's OS manages all ramdisk IO through its common device routines.

The Ramdisk must be formatted with FORM or FORM3MEG and each CRU address is limited to a maximum disk size of 800K or 3.2MB, respectively.  The OS may be loaded from the ramdisk however, there are additional steps required to make this work properly due to cluster allocation deficiencies.

Geneve OS v7.0 provides routines to format and use the ramdisk as one contiguous 'ram drive', formatted to the Myarc hard drive specifications.  It will also allow for OS booting without any additional corrections.

_The Geneve OS v7.0 release date is pending resolution of a file IO corruption bug in the low level hard drive routines._


