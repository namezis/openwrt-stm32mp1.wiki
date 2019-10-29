# openwrt-stm32mp wiki

This repository demonstrates how to setup OpenWRT on STM32MP1 DK2 board.

I would like to thank Thomas Petazzoni who implemented 
[Building a linux system for the stm32mp1 basic system](https://bootlin.com/blog/building-a-linux-system-for-the-stm32mp1-basic-system/) using Buildroot build system.

I did want to use OpenWRT because it is easy to customise, debug, and add own packages.
The way OpenWRT is using Make to drive the processing of the build is easy to follow, and can be quickly customised to a specific solution. 

In the above some my question how can one easy debug the subsystems, when I have a moment I will create sample page showing how to use VisualGDB do debug uci processing. That is using Windows 10 as interface, Mint as host build system and STM32MP1-DK2 as target.

# Toolchain

Every build system requires toolchain to produce binaries that can execute on target system.
Normally, the target system is of different architecture to the hosting environment, and care must be taken to select one that works.

Some would use ready to download toolchain like [GNU Embedded Toolchain for Arm](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads), other would build their own with [crosstool-NG](https://crosstool-ng.github.io/docs/introduction/). I have used OpenWRT to build for me the toolchain, glibc, and all required tools.



