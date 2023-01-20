```
Copyright Motorola Inc. 1988 - 1994, All Rights Reserved

MVME187 Debugger/Diagnostics Release Version 2.3 - 12/16/94
COLD Start

Local Memory Found =04000000 (&67108864)

MPU Clock Speed =33Mhz

187-Bug>nbo
Network Booting from: VME187, Controller 0, Device 0
Loading: tftpboot.bin

Client IP Address      = 10.0.1.215
Server IP Address      = 10.0.1.209
Gateway IP Address     = 10.0.1.254
Subnet IP Address Mask = 255.255.255.0
Boot File Name         = tftpboot.bin
Argument File Name     = netbsd

Network Boot File load in progress... To abort hit <BREAK>

Bytes Received =&29656, Bytes Loaded =&29656
Bytes/Second   =&29656, Elapsed Time =1 Second(s)

>> NetBSD/mvme88k MVME187 tftpboot [1.3]
>> (tmcintos@alderaan.astro.net, Fri Jun 13 01:58:23 CDT 2008)
2129700+72796+216908 [149184+131865]=0x51b8b0
Start @ 0x80000 [1=0x556ba8-0x59b8b0]...
Controller Address 0xfff46000
bootcons: Boot console installed.
CPU0 is associated to 2 MC88200 CMMUs
Copyright (c) 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003, 2004, 2005
    The NetBSD Foundation, Inc.  All rights reserved.
Copyright (c) 1982, 1986, 1989, 1991, 1993
    The Regents of the University of California.  All rights reserved.

NetBSD 3.0.1_STABLE (GENERIC) #0: Mon Jun  2 01:17:48 CDT 2008
        tmcintos@alderaan.astro.net:/Exports/Users/tmcintos/Development/NetBSD/wc-clean/trunk/build/mvme88k/obj/sys/arch/mvme88k/compile/GENERIC
total memory = 65536 KB
avail memory = 57804 KB
mainbus0 (root): Motorola MVME187, 33MHz
cpu0: M88100 rev 0xb, 2 CMMU
cpu0: M88200 (16K) rev 0x9, full Icache, M88200 (16K) rev 0x9, full Dcache
pcctwo0 at mainbus0 addr 0xfff42000: Peripheral Channel Controller (PCCchip2), Rev 0
lpt0 at pcctwo0 offset 0x0 ipl 3: PCCchip2 Parallel Printer
osiop0 at pcctwo0 offset 0x5000 ipl 2: NCR53C710 rev 2, 66MHz, SCSI ID 7
scsibus0 at osiop0: 8 targets, 8 luns per target
clmpcc0 at pcctwo0 offset 0x3000 ipl 3: Cirrus Logic CD2401 Serial Controller
clmpcc0: 4 channels available, console on channel 0.
clock0 at pcctwo0 offset 0x0 ipl 5
iee0 at pcctwo0 offset 0x4000 ipl 3: Intel 82596CA address 08:00:3e:25:6c:58
timekeeper0 at pcctwo0 offset 0x7e000: mk48t08 Time-Keeper RAM
timekeeper0: 8192 bytes NVRAM plus Realtime Clock
Kernelized RAIDframe activated
scsibus0: waiting 2 seconds for devices to settle...
boot device: iee0
root on iee0
nfs_boot: trying DHCP/BOOTP
iee0: iee_watchdog: setup timeout 1
iee0: iee_watchdog: setup timeout 2
nfs_boot: DHCP next-server: 10.0.1.209
nfs_boot: my_name=mvme88k
nfs_boot: my_domain=astro.net
nfs_boot: my_addr=10.0.1.215
nfs_boot: my_mask=255.0.0.0
nfs_boot: gateway=10.0.1.254
root on alderaan.astro.net:/Exports/mvme88k
root file system type: nfs
WARNING: bad date in battery clock -- CHECK AND RESET THE DATE!

CPU 0 Error Exception
R00-05: 0x00000000  0x0025bcfc  0x00000004  0x00000010  0x00000000  0x00000030
R06-11: 0x00000004  0x0000000b  0x00000007  0x00000998  0x00000020  0x00000030
R12-17: 0x00000668  0x00000010  0x00000000  0x00000006  0x00004040  0x00100000
R18-23: 0x011fa058  0x00282a50  0x0000f000  0x00550000  0x00000000  0x0025b990
R24-29: 0x01188030  0x00000020  0x55555555  0x55555555  0x55555555  0x55555555
R30-31: 0x076a0240  0x0769fec8
sxip 25b992 snip 25b996 sfip 25b99a
fpsr 55555555 fpcr 55555555 epsr a00003f0 ssbr 0
fpecr 55555555 fphs1 55555555 fpls1 27f288 fphs2 3010 fpls2 55555555
fppt 55555555 fprh 55555555 fprl 55555555 fpit 55555555
vector 10 mask 55555555 mode 1188020 scratch1 55555555 cpu 0x0
panic: unrecoverable exception 10
Stopped at      netbsd:cpu_Debugger+0x4:                tb0     0, r0, 0x84
db> bt
stack base = 0x514e40
(0) netbsd:cpu_Debugger+0x4(stackless)
(1) netbsd:panic+0x16c
(2)?netbsd:m8820x_cmmu_sync_cache
db> r
syncing disks... done
```