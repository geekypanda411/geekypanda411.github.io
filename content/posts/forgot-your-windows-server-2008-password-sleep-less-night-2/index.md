---
title: "Forgot your Windows Server 2008 Password? (Sleep Less Night #2)"
date: 2019-11-19
categories: 
  - "tricks"
  - "windows-password-tricks"
tags: 
  - "bash"
  - "chntpw"
  - "cli"
  - "geek"
  - "hacking"
  - "intel"
  - "kali"
  - "linux"
  - "pendrive"
  - "privacy"
  - "sam"
  - "ssh"
  - "system"
  - "terminal"
  - "troubleshooting"
  - "usb"
  - "virtual-box"
  - "virtual-machine"
  - "vulnerability"
  - "windows"
cover:
  image: "images/hqdefault-e1574206988178.jpg"
---

I forget things a lot! And recently just a few hours ago forgot the password to my eval version of Windows Server 2008 R2 VM on virtualbox (Yes, I am broke!). I set it up a day ago to check how well does the new RDP exploit in metasploit framework works and that blog post would have been published by now if I had not forgot the password. So here is what I did!

1. In the Device section of Target VM, under optical discs, Select a kali iso to live boot.
2. Restart the target VM and Live boot into Kali.
3. Navigate to the Drive partition with the Windows OS and open terminal there.(For some reason I keep forgetting how to use mount!)
4. Navigate to C:\\Windows\\System32\\config and you'll see SAM and SYSTEM files there when you ls.
5. Now we will use chntpw -l SAM as shown, This will list all the users on that system.![chntpw1.png](images/chntpw1.png)
6. As we see I only had Administrator so the next step will specify User, chntpw -u Administrator SAM![chntpw3.png](images/chntpw3.png)
7. It will show you a number of option, I used 1 (Clear password) and then 2 (Unlock user, Just to be sure). Boom Done.![chntpw4.png](images/chntpw4.png)
8. Then finally it asks if you want to save changes, Obviously we do so answer y.

Reboot the system and Your windows server won't ask you for admin password. It works on other versions of windows too. Fast and easy, easier than using john to brute force windows password.
