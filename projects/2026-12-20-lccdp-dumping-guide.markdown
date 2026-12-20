---
title: "Love Chu☆Chu!!! Dumping Guide"
layout: page
permalink: "/projects/lccdp-dumping-guide.html"
active_tab: guides
date: 2026-12-20 00:00:00 +0100
excerpt: <p>Dumping guide for our Love Chu☆Chu!!! patches.</p>
---

# Legal Notice

<a style="color: red; text-decoration: none;">Dumping video game software may be subject to copyright and software distribution laws that differ by country. We do not promote or condone piracy. Please review the laws and policies of your country and dump only discs that you legally own.</a>

## CHAOS;HEAD Love Chu☆Chu! (PlayStation 3)

### Method 1: Dumping from a PC

#### Prerequisites

- [A compatible Blu-ray Drive](https://rpcs3.net/quickstart#dumping_drives)
- [ps3-disc-dumper](https://github.com/13xforever/ps3-disc-dumper/releases/latest)

#### Steps

1. Launch <b>ps3-disc-dumper</b> and select a destination folder in the settings.
2. Put the disc in the disc drive, it may take some time for the app to get keys required for the decryption.
3. Once the app is ready to dump, press “Start” and wait until the process finishes.
4. You now have a decrypted dump at the location you specified at step 2.

### Method 2: Dumping from a jailbroken PlayStation 3

<b>This method requires a CFW or a HEN PS3.</b>

(CFW) steps are only for a CFW console, (HEN) steps are only for a HEN console.<br>
HEN consoles can’t decrypt .ISOs, and will thus require additional steps.

#### Prerequisites

- A jailbroken PlayStation 3.
- [ManaGunZ](https://github.com/zarh/managunz/releases/latest) installed on your PlayStation 3.

#### HEN only prerequisites

- [ps3dec](https://github.com/Redrrx/ps3dec/releases/latest)

#### Steps

##### On your PlayStation 3

1. Launch ManaGunZ.
2. (CFW) Enable “MGZ log” in the settings (prevents possible issues).
3. Select CHAOS;HEAD らぶChu☆Chu! and press triangle.
    ![CHAOS;HEAD Love Chu☆Chu! in ManaGunZ]({{ "/uploads/lccdp_chlcc_dump_managunz_list.png" | relative_url }}){: style="max-width: 100%; max-height: 400px; width: auto; height: auto;"}
    1. (CFW) Select “Dump decrypted Blu-Ray disc.”
    2. (HEN) Select “Dump encrypted Blu-Ray disc.”

    ![ManaGunZ Game Options menu]({{ "/uploads/lccdp_chlcc_dump_managunz_options.png" | relative_url }}){: style="max-width: 100%; max-height: 400px; width: auto; height: auto;"}

4. Select dump directory and press X.
5. Transfer the game ISO to your PC via FTP, flash drive, or any other way.

##### On your PC

1. (HEN) Find the dkey (last column) for “Chaos;Head Love Chu Chu! (Japan).iso” on [this website](https://ps3.aldostools.org/dkey.html).
2. (HEN) Unpack ps3dec, open a console inside the unpacked folder, and the run following command after replacing relevant values: <code>ps3dec "path/to/game.iso" -k <dkey></code>.
3. (HEN) The decrypted file will be created near your game ISO.
4. Unpack files from the decrypted ISO, which you can do with tools like 7zip, WinRAR or Windows (8-11) built-in mounting.
5. You now have a decrypted dump.

#### Verifying dump decryption

You can additionally verify that your game was dumped and decrypted correctly by comparing checksums for the PS3_GAME/USRDIR/EBOOT.BIN file.

MD5: <code>2EA5B346F865615963DFE0447069A5BB</code><br>
SHA1: <code>A80D463634E626781268BB2BE803B3FA42CCB0C8</code>

## CHAOS;CHILD Love Chu☆Chu!! (PlayStation 4)

### Dumping from a jailbroken PlayStation 4

#### Prerequisites

- A jailbroken PlayStation 4.
- [Itemzflow Game Manager](https://github.com/LightningMods/itemzflow/releases/latest) installed on your PlayStation 4.
- A flash drive with more than 6 GB of free space formatted in exFAT or FAT32.

#### Steps

1. Insert the flash drive into your PlayStation 4, and slide in the disc.
2. Open Itemzflow, and select CHAOS;CHILD らぶChu☆Chu!!
3. Select “Dump,” “Dump All,” and wait for the process to finish. You may choose “no” while prompted for GP4 creation.
   ![Dump option in Itemzflow]({{ "/uploads/lccdp_cclcc_dump_itemzflow.png" | relative_url }}){: style="max-width: 100%; max-height: 400px; width: auto; height: auto;"}

4. You now have a dump of the game on you flash drive, and can transfer the files to your PC.

#### Verifying dump decryption

You can additionally verify that your game was dumped correctly by comparing checksums for CUSA07047/eboot.bin file

MD5: <code>1D355C6BC87406ACDA45EBDF98430227</code><br>
SHA1: <code>F3ABB81001904D982F308BB70E54789B1F76E1AB</code>
