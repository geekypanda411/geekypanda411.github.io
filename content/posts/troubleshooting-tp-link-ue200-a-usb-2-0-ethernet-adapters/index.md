---
title: "Troubleshooting tp-link UE200 a USB 2.0 Ethernet adapters."
date: 2018-11-21
tags: 
  - "adapter"
  - "bash"
  - "cli"
  - "ethernet"
  - "geek"
  - "kali"
  - "kernel"
  - "lan-adapter"
  - "linux"
  - "modules"
  - "realtek"
  - "rtl8152b"
  - "terminal"
  - "troubleshooting"
  - "usb-2-0"
---

My laptop does not have a RJ-45 or Ethernet port, not because it is one of those slim ultrabooks but because it is cheap, very very cheap. So what I do when i need to use lan, I use a USB-Ethernet adapter and recently I bought a new one. TP-Link UE200 a usb 2.0 ethernet adapter with rtl8152b chipset.

![TP651l\_1](images/tp651l_1.jpg)

It was working fine on windows but on my Kali (kernel: 4.18.0-kali2) it was extremely unreliable, dropped packets and worked rarely that too for short durations. I was really confused as the kernel had r8152 module pre-installed and loaded, _**modinfo r8152**_ indicated that it was all fine, all my proxy parameters were right and the static IP setup too was fine. I searched around and didn't find much.

Just when I was starting to feel too sleepy to continue, I thought of reinstalling the module. This is how I did it.

1. Visit realtek's site (which for no reason defaults to Chinese) and download the required rtl8152b driver source package for Linux.
2. Extract the archive contents and in that directory right click and select Open in Terminal.
3. In terminal enter _**make**_ and wait for it to finish successfully. Before doing this make sure you have **build-essentials and linux kernel headers** installed.
4. make will create a file named **r8152.ko** in that folder.
5. Then _**cp /lib/modules/(kernel being used uname -r)/kernel/drivers/net/usb/r8152.ko /root/r8152.ko.bak**_ this will copy the existing module and save it in your home folder.
6. Now **_cp /root/directory/to\_the\_newly\_compiled\_module/r8152.ko_ /lib/modules/(kernel being used uname -r)/kernel/drivers/net/usb/r8152.ko**  copies the newly compiled module to kernel/drivers/net/usb/ folder.
7. File size difference in those two modules (Version 1.something and 2.something) was almost a megabyte.
8. Now _**modprob r8152**_ just to make sure the new one is loaded, _**modinfo r8152**_ will show you a newer version, in my case it jumped from 1.something to 2.something.
9. Now you'll have to _**update-initramfs**_ and it may not be necessary but you should also _**update-grub**_.
10. After all this go for a _**reboot**_ to settle things down.

This fixed my problem and now the Ethernet adapter works as it should. I loved troubleshooting it and the final result was even more rewarding, a peak download speed of 12.46MBps.

 

Content in Bold Italics corresponds to commands, some directly usable others need a little bit tinkering like replacing "(kernel being used uname -r)" with output of _**uname -r**_.

I Use Kali Linux and I am guilty of using root account for most of what I do, you may need to use _**sudo**_ when running some of these commands on a different distribution.
