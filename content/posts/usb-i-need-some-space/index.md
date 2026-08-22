---
title: "USB, I need some Space!"
date: 2019-07-12
categories: 
  - "tricks"
tags: 
  - "bash"
  - "bootable"
  - "cli"
  - "dd"
  - "diskpart"
  - "geek"
  - "linux"
  - "pendrive"
  - "rufus"
  - "terminal"
  - "troubleshooting"
  - "usb"
  - "usb-2-0"
  - "usb-3-0"
  - "windows"
cover:
  image: "images/37-373709_computer-clipart-pendrive-usb-flash-drive.png"
---

**TLDR: cmd(administrator) -> _diskpart_ -> _list disk_ -> _select disk {No. of your pendrive}_ -> _clean_ -> _create partition primary_ -> _select partition 1_ -> _active_ -> _format fs=fat32_ -> _assign_**

**WARNING & DISCLAIMER: IF YOU CHOOSE THE WRONG DISK YOU CAN END UP LOOSING DATA AND I WILL NOT BE RESPONSIBLE FOR THAT! DO NOT DRINK AND DISKPART!**

For a OS hopper pendrives are always in short supply and in such situation you need to reclaim a bootable as soon as you can. Today we are going to talk about it.

So I am a proud OS hopper, what does that mean? Well it means I can not stay on a single OS for too long, whenever I see a new Linux/BSD Distro, Windows version or even something like ReactOS I get my pendrive out, turn it into a bootable and try that OS. It's even true for my phone! I change Custom ROM's almost every week, sometimes 2-3 times a day... I know it's sort of a time waste but It's satisfying! 

I have 4 USB flsh drives and sometimes they too seem less, for dd messes with the pendrives partition table and thus makes reusing them a chore. I used to use gparted on linux but sometimes you don't have linux available and I don't like installing extra software on windows so it becomes a mess. Recently I found out how to handle this situation using windows only!

All you need is an administrator CMD and diskpart (present by default) and the pendrive you wish to reoair. So here is How we go;

1. Plug in the pendrive and search CMD and click Open as Administrator.
2. Enter the following command **_diskpart_**
3. Then enter _**list disk**_
4. Then select your pendrive (You'll have to recognize it from the displayed capacity) using _**select disk n**_ where n is the number corresponding to your pendrive in the previous list.
5. Then to clean the pendrive enter _**clean**_
6. After this you need to create a partition, enter _**create partition primary**_
7. Then select the partition using _**select partition 1**_
8. Then you have to  activate it using _**active**_
9. Now the most time consuming part, you have to format it to FAT32 file system. For this enter _**format fs=fat32**_
10. It will take some time don't worry you'll see a progress percentage, after it is done you now just have to make windows assign that drive a letter. For this all you have to do is enter _assign_.
11. Done!

You get your pendrive back and now you can head on to the next test operating system.
