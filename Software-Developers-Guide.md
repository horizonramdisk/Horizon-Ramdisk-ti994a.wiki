### Software Developers Guide

See https://github.com/horizonramdisk/Horizon-Ramdisk-ti994a/tree/master/Tech%20Docs

The following excerpt is from the introduction page:

The Horizon RAMDisk(HRD) series cards for the TI-99/4A have both been a favorite of users and long lived in terms of aftermarket production and capability upgrades.  The latest iteration of the HRD series is the HRD4000B and, like the HRD4000, hosts seventeen battery backed Static RAMs (SRAMs), the Phoenix modification, the RAM Block Operator (RAMBO) modification and the optional 32kmemory expansion as integral circuitry on a single board.  Unlike the HRD4000 and its predecessors, it provides access to two swappable (6k/6k) SRAM Device Service Routine (DSR) memory pages in each card mode for DSR software routines.

The purpose of this document is to provide you, the software developer, with knowledge of how the HRD4000B functions/behaves from a software perspective; to understand and utilize all of its capability to create upgrades or new functionalities. After all, the HRD4000B at its most basic level is a card containing battery-backed SRAM under control of a CRU interface with a battery-backed programmable DSR!  The card’s original and enduring purpose is to function as a solid-state floppy disk drive.  However, it is quite feasible to change the purpose of the card entirely by simply re-writing the DSR.

Even though this document is focused on software control of the HRD, it will be necessary to present at least a top level explanation of some of the circuitry and architecture, especially in reference to Phoenix and RAMBO operations.  Those explanations will be sprinkled throughout the document as needed.  It is also assumed that you, as the software developer and devoted hobbyist, have knowledge of the TI-99/4A standards and assembly language. But, before diving into the details of the card, a short history is in order as well as some definitions of terms for our discussions.