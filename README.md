# hedgehopper
HedgeHopper is a custom PlayStation 2 game engine built for locked 60fps performance. Featuring a zero-parse v3/v4 binary asset pipeline, dynamic MIPS s7 symbol linking, asynchronous IOP OVERLORD streaming, Havok physics, and live Ethernet REPL code hot-swapping.

FYI, HedgeHopper.iso is a tech demo for HedgeHopper. Now, it consists of 5 files:
├── ./cdvdfsv.irx
├── ./cdvdman.irx
├── ./HEDGE.ICD
├── ./SLES_517.55
└── ./SYSTEM.CNF
SLES_517.55 is meant to decrypt and load HEDGE.ICD, which goes to the browser. cddvdman and cdvdfsv are needed so it won't get the file before the CD/DVD layer is even initlaized.
