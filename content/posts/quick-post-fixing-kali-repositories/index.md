---
title: "Quick Post! Fixing Kali Repositories"
date: 2020-04-05
categories: 
  - "tricks"
tags: 
  - "bash"
  - "ftp"
  - "geek"
  - "hacking"
  - "kali"
  - "kernel"
  - "linux"
  - "system"
  - "terminal"
  - "troubleshooting"
cover:
  image: "images/kali-linux-black-e1586108798134.jpg"
---

TLDR: terminal -> sudo nano /etc/apt/sources.list ->edit source from **deb http://http.kali.org/kali kali-rolling main non-free contrib** to **deb https://ftp.halifax.rwth-aachen.de/kali kali-rolling main non-free contrib** \-> control+o to save -> Test speeds

So Kali is awesome! I had it as an install on my system for some time and it easily doubled as a easy to use Linux system for occasional actions/tasks that needed Linux. Recently someone really special was trying to install Kali on Virtual Box and the "Select and Install applications" part caused the installation to take 5+ Hours when diagnosed the network's achievable top speed was not the issue. This immediately reminded me of something I had faced and had found ways to resolve.

You all probably know that by default the repository source in your Kali's /etc/apt/sources.list is just a placeholder for the server nearest to your ip location, this is done so as to provide best possible speeds and a distributed framework. But when that nearest server belongs to an Indian Institution the objective more often than not stands defeated.

This was the exact problem, the network was ready for higher throughput, the device was capable, the link was set but the package repository server on the other side was just not capable or probably had been resource constrained. This lead to speeds as low as a few KB/s.

Thankfully, It's Linux and you can edit your /etc/apt/sources.list with nano (Lets not fuel the best terminal based editor war). I personally like the RWTH-Aachen's mirror and we will use that as an example.  Follow these steps:

1. Open terminal.
2. Enter the following command sudo nano /etc/apt/sources.list
    
    \[caption id="attachment\_279" align="alignnone" width="1202"\]![kalisrcs0](images/kalisrcs0-e1586108353227.png) nano /etc/apt/sources.list\[/caption\]
3. You'll see this "**deb http://http.kali.org/kali kali-rolling main non-free contrib**"
4. Editing it, replace the url part before kali-rolling and after deb to the url of repository you like (you can see the official [mirrorlist](https://http.kali.org/README.mirrorlist) here).
5. In our case I'll replace "**http://http.kali.org/kali**" with "**https://ftp.halifax.rwth-aachen.de/kali**" and the end result will look something like "**deb https://ftp.halifax.rwth-aachen.de/kali kali-rolling main non-free contrib**"![kalisrcs1](images/kalisrcs1-e1586108436168.png)
6. Save it with Control+o then enter.

This will increase the package download speeds, in my case the speeds went from 20-40KB/s to upto 2.0MB/s. Enjoy, Happy hacking and Stay safe!
