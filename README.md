# TurboDOS

TurboDOS is a networked, multi-user operating system for Z80 and 8086
computers that runs CP/M programs. It was written by Software 2000, Inc.

## New release: TurboDOS 1.44 (December 25, 2026)

TurboDOS 1.44 is the first release since 1.43 of 1986. It is built from source,
has no serial numbers, and DATE and DIR show the right year after 1999.

| Version | Ready to run | Sources |
|---|---|---|
| Z80, in the SIMH simulator | [turbodos-1.44-z80-simh.zip](https://github.com/TurboDOS/TurboDOS_Z80/blob/main/images/turbodos-1.44-z80-simh.zip) | [TurboDOS_Z80](https://github.com/TurboDOS/TurboDOS_Z80) |
| 8086, for PCs with several processors | [turbodos-1.44-pcsmp.zip](https://github.com/TurboDOS/TurboDOS86/blob/main/images/turbodos-1.44-pcsmp.zip) | [TurboDOS86](https://github.com/TurboDOS/TurboDOS86) |
| RomWBW boards (Z80 and Z180), such as the RC2014 and the SC126 | the Z80 disk is the RomWBW version | [RomWBW](https://github.com/TurboDOS/RomWBW) |

Both disks start by themselves and hold all operating system sources, with
command files that rebuild TurboDOS on the disk. With
[tdfsd](https://github.com/TurboDOS/tdfsd), Linux directories become TurboDOS
drives. The manuals are in
[TurboDOS86/docs/manuals](https://github.com/TurboDOS/TurboDOS86/tree/main/docs/manuals).

## This repository: release 1.43

The commands of the original release 1.43, as shipped: Z80 in `z80-commands`,
8086 in `8086command-system.zip`.

## Licensing and history

Mike Bush and Ron Raikes are the founders of Software 2000 Inc.

Quoted from Per Frejvall's post on comp.os.cpm:
TurboDOS is now free!
Bearer of good news, it is good to be!
Message from Mike Busch, co-founder of Software 2000 and creator of
TurboDOS:

"Per, Software 2000, Inc. Is no longer enforcing its copyright on
TurboDOS. Have fun with it, and thanks for asking. Mike"

Can you ask for more?
The bad part is that they don't have sources anymore.

We are now working to recover as much of TurboDOS as possible.
Please send a pull request or contact admin@turbodos.org if you have anything that can be added to this repository.

