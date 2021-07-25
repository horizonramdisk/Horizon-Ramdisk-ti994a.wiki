# **Horizon Ramdisk Wiki**

The Horizon Ramdisk is a battery-backed RAM-based storage device for the TI-99/4A home computer and the Myarc Geneve 9640 computer.  The original peripheral card was released during the 1980s when slow, 90K floppy disks were the most common storage medium.

## Hardware
The next hardware revision, the Horizon Ramdisk 4000B, is nearing public release.  See AtariAge [HRD 4000B](https://atariage.com/forums/topic/294844-hrd-4000b/) topic.

Key features: 
* 512K x 16 (8MB) single layer populated memory
* stability enhancements
* RAMBO memory option
* 32K DSR

Hardware iterations include the HRD+, Horizon 2000, 3000, 3000B, 4000, and 4000B series cards.  As memory chip sizes increased and cost per chip decreased, it became feasible to build Ramdisks with larger capacities. Double- and triple-stacked 8K chips were commonly seen in the early days with 32K, 128K, and 512K options by the 90s.


## Software
The most recent software enhancements were released 14 March 2020.  See AtariAge 
[ROS CFG Development](https://atariage.com/forums/topic/222710-horizon-ramdisk-ros-and-cfg-development/) and [Geneve OS](https://atariage.com/forums/topic/315658-geneve-os-development-discussion/) topics.  

Key components: 
* [ROS](https://github.com/horizonramdisk/Horizon-Ramdisk-ti994a/tree/master/ROS) - Ramdisk Operating System, provides the "driver" and associated file management and CALL subprograms
* [CFG](https://github.com/horizonramdisk/Horizon-Ramdisk-ti994a/tree/master/CFG) - Configuration program, loads the ROS into Ramdisk and provides options to format and set up the system
* MENU - An auto-start menu system
* [GenCFG](https://github.com/horizonramdisk/Horizon-Ramdisk-ti994a/tree/master/GENCFG) - Geneve configuration/formatter with disk and 'ramHD' partition support; see MDOS 7.30 release (https://www.9640news.com/mdos/mdos-7-30-released/) 

Source code for ROS, CFG, GenCFG, and related programs will be maintained in this repository.

