Welcome to the NetBSD-luna88k wiki!

NetBSD/m88k
===========

A port of [NetBSD](http://www.netbsd.org/) to the [m88k](http://en.wikipedia.org/wiki/M88k) architecture. Currently, work is focused on porting the OS to the [mvme88k platform](http://badabada.org/hardware.html), specifically, the [MVME197LE](http://badabada.org/mvme197le.html) and [MVME197SP](http://www.badabada.org/mvme197spdp.html) boards ([photos of my system](/NetBSD/wiki/TkmMvme197Photos)). This port is based on the existing OpenBSD/mvme88k port and the NetBSD/mvme68k port.

Status (7/12/2008)
------------------

*   [MVME 187 #1 almost boots GENERIC kernel with NFS root](/NetBSD/wiki/MVME187_1BootStatus)
*   [MVME 187 #2 almost boots GENERIC kernel with NFS root](/NetBSD/wiki/MVME187_2BootStatus) (doesn't recognize SCSI disk - note 66MHz vs 50MHz with other boards)

Status (6/2/2008)
-----------------

*   "make distribution" should now complete if flags are passed to ignore missing files in distribution.
*   82596 Ethernet driver (iee0) integrated \[buggy\].
*   [MVME 197DP boots GENERIC kernel with NFS root](/NetBSD/wiki/MVME197DPBootStatus)
*   Can run minimal shell from NFS root, but not standard init (exits with code 1); 'ls -l /' hangs.

Status (10/26/2006)
-------------------

*   GCC 3.3.6-based ELF toolchain "working" (m88k.org ELF patch plus additional modifications)
*   Latest code from OpenBSD current (3.9+) and NetBSD 3.0.1\_STABLE merged.
*   [MVME 197LE boots installation RAMDISK.](/NetBSD/wiki/MVME197LEBootStatus)
*   [MVME 197SP boots installation RAMDISK.](/NetBSD/wiki/MVME197SPBootStatus)
*   Network is functional--can mount NFS share from Mac OS X machine.
*   OpenBSD BusSwitch? driver integrated (bussw0).
*   NetBSD PCC2 driver (pcctwo0) integrated.
*   NetBSD PCC2 clock driver (clock0) integrated.
*   NetBSD CD2401 driver (clmpcc0) integrated.
*   NetBSD MK48Txx driver (timekeeper0) integrated.
*   NetBSD Printer Port driver (lpt0) integrated.
*   NetBSD SCSI driver (osiop0) integrated--properly detects attached SCSI drive.
*   NetBSD MVME Ethernet driver (ie0) integrated \[incomplete; stalled on bug described in ticket [#1](/NetBSD/ticket/1 "defect: ping -f causes kernel panic (assigned)")\].
*   No VME drivers up yet.
*   Garbage spewed over RS-232 when attempting to launch normal /bin/sh (see ticket [#4](/NetBSD/ticket/4 "defect: Garbage spewed over RS-232 when attempting to launch normal /bin/sh (new)")).
*   Current [TODO list](/NetBSD/wiki/TODO).

Wiki Sections
-------------

*   [RecentNetBSDChanges](/NetBSD/wiki/RecentNetBSDChanges)
*   [MVME88K Platform](/NetBSD/wiki/mvme88k)
*   [TroubleShooting](/NetBSD/wiki/TroubleShooting)

Downloads
---------

*   [m88k toolchain for Darwin/PowerPC (11.5 MB)](http://hoth.radiofreeomaha.net:3000/NetBSD/tools-Darwin-ppc.tar.bz2) I'm using this on Mac OS X 10.4.10. Note: You will need to update tools/Darwin/bin/nbmake-mvme88k for your environment (or have build.sh do it for you). TOOLDIR should point at tools/Darwin/.
*   [2007.09.13 Source Snapshot (217 MB)](http://hoth.radiofreeomaha.net:3000/NetBSD/NetBSD-m88k-src-20070913.tar.bz2) This should be a valid SVN working copy.
*   SVN repository is [http://hoth.radiofreeomaha.net:3000/svn/NetBSD/](http://hoth.radiofreeomaha.net:3000/svn/NetBSD/).

Links
-----

*   [OpenBSD/mvme88k resource page](http://miod.online.fr/mvme88k/)
*   [OpenBSD/mvme88k](http://www.openbsd.org/mvme88k.html)
*   [OpenBSD/luna88k](http://www.openbsd.org/luna88k.html)
*   [OpenBSD/aviion](http://www.openbsd.org/aviion.html)

*   [NetBSD/mvme68k](http://www.netbsd.org/Ports/mvme68k/)
*   [NetBSD port-88k mailing list](http://mail-index.netbsd.org/port-m88k/)

*   [badabada.org Hardware Page](http://www.badabada.org/hardware.html)
*   [m88k.org](http://www.m88k.org/)
*   [MC88110UM on bitsavers.org](http://www.bitsavers.org/pdf/motorola/_dataBooks/88000/MC88110UM_88110_Users_Manual_1991.pdf)

*   [A Tour through the NetBSD Source Tree](http://ezine.daemonnews.org/200203/netbsdsrctree1.html)

*   [autoconf(9) man page](http://netbsd.gw.com/cgi-bin/man-cgi?autoconf+9+NetBSD-current)
*   [bus\_space(9) man page](http://netbsd.gw.com/cgi-bin/man-cgi?bus_space++NetBSD-current)
*   [bus\_dma(9) man page](http://netbsd.gw.com/cgi-bin/man-cgi?bus_dma+9+NetBSD-current)
*   [config(9) man page](http://netbsd.gw.com/cgi-bin/man-cgi?config+9+NetBSD-current)
*   [ddb(4) man page](http://netbsd.gw.com/cgi-bin/man-cgi?ddb++NetBSD-current)
*   [driver(9) man page](http://netbsd.gw.com/cgi-bin/man-cgi?driver+9+NetBSD-current)

*   [makefs(8) man page](http://netbsd.gw.com/cgi-bin/man-cgi?makefs+8+NetBSD-current)
*   [mdsetimage(8) man page](http://netbsd.gw.com/cgi-bin/man-cgi?mdsetimage+8+NetBSD-current)
*   [options(4) man page](http://netbsd.gw.com/cgi-bin/man-cgi?options+4+NetBSD-current)

CVS
---

*   [OpenBSD Kernel CVSweb](http://www.openbsd.org/cgi-bin/cvsweb/src/sys/)
*   [NetBSD Kernel CVSweb](http://cvsweb.netbsd.org/bsdweb.cgi/src/sys/)