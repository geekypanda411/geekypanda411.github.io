---
title: "Automating Malware Analysis with Cuckoo"
date: 2022-04-03
categories: 
  - "malware-analysis"
tags: 
  - "analysis"
  - "automated-malware-analysis"
  - "automation"
  - "bash"
  - "cuckoo"
  - "debug"
  - "geek"
  - "hacking"
  - "linux"
  - "malware"
  - "python"
  - "terminal"
  - "troubleshooting"
  - "ubuntu"
  - "volatility"
cover:
  image: "images/sc_u1.png"
---

Cuckoo is an automated malware analysis sandbox tool. The best part is it is opensource and free. The thing about malware analysis is that however good you get there is just too much malware and analysing all of it manually is not practical in all situations, It will consume a lot of your time and drain you so what do you do? You automate it, but without a tool like cuckoo its difficult, at least for those of us who are not very good with coding or just don't have that much time/money.

Another benefit is that you can customize its operations and reporting relatively easily and if you want to you can code modules and bring in extra functionalities (If you do so, please think of open sourcing them, if it helps one it probably will help many!).

Also in cases where you don't want to submit the samples to similar online sandbox tools(for whatever reason) you can use cuckoo knowing that your sample will stay inside your trusted network(unless configured otherwise). You can also customise reports to your liking.

It also supports a wide variety of inputs, be it executable files targeting different operating systems, emails, urls etc

Convinced with these benefits I decided to install and setup my own cuckoo sandbox. We will keep it simple and I will mention things the way I implemented them, there are probably a hundred other ways(and probably better) to install and setup cuckoo but this is how I did It!

## Installation Steps

1. **USE Ubuntu 18.04** as the later versions do not have python2.7 support by default and adding the support would add to the complexity.

3. I used Ubuntu 18.04 Server edition VM(Virtualbox coz free) on a Linux based host system. Ubuntu 18.04 Server edition has a very low idle system resource usage allowing cuckoo and its virtual machines to use the most of the allotted resources.

5. The Ubuntu 18.04 Server VM had following settings in VirtualBox(Only relevant options displayed):
    - **Name:** Ubuntu1804\_Cuckoo
    
    - **RAM:** 8922MB
    
    - **Processor Cores:** 4 Virtual Cores(Intel CPU)
    
    - **Nested VT-x/AMD-V:** Enabled(Using Below command)
        - `VBoxManage modifyvm Ubuntu1804_Cuckoo --nested-hw-virt on`
    
    - **Network Adapters:**
        - NAT (For internet access, required for installation and later while analysis)
        
        - Host Only Adapter (For direct access via ssh/vnc to the Ubuntu 18.04 Server VM)

7. After the OS installation is complete update and upgrade the system:
    - `sudo apt update`
    
    - `sudo apt upgrade`

9. Install Virtual Box Guest additions(Needed for sharing files via shared folders, not necessary):
    - Insert Guest additions CD into VM from Devices>Install Guest Additions.
    
    - `sudo mkdir /media/cdrom`
    
    - `sudo mount /dev/cdrom /media/cdrom`
    
    - `sudo apt-get install -y dkms build-essential linux-headers-generic linux-headers-$(uname -r)`
    
    - `sudo /media/cdrom/VBoxLinuxAdditions.run`

11. Time to install dependencies:
     - `sudo apt install python python-pip python-dev libffi-dev libssl-dev python-virtualenv python-setuptools libjpeg-dev zlib1g-dev swig -y`
     
     - `sudo apt install mongodb postgresql libpq-dev virtualbox -y`
     
     - `sudo apt-get install tcpdump apparmor-utils -y`

13. Other tutorials may tell you to create a new user for cuckoo but I skimped on it and used my existing user let us call it "myusername".

15. Create a group called pcap and add yourself to it.
     - `sudo groupadd pcap && sudo usermod -a -G pcap myusername`

17. Allow members of pcap group to use tcpdump, set its capabilities, verify them and disable apparmor profiles of it:
     - `sudo chgrp pcap /usr/sbin/tcpdump`
     
     - `sudo setcap cap_net_raw,cap_net_admin=eip /usr/sbin/tcpdump`
     
     - `getcap /usr/sbin/tcpdump`
     
     - `sudo aa-disable /usr/sbin/tcpdump`

19. Add yourself to group vboxusers:
     - `sudo usermod -a -G vboxusers cuckoo`

21. Install m2crypto python package;
     - `sudo pip install m2crypto`
     
     - The install guide suggests a specific version but i installed the lates and it worked.

23. Download the linked script:
     - `wget https://raw.githubusercontent.com/geekypanda411/scripts/master/cuckoo_install_subpart.sh`

25. Now would be a good time to start screen or any terminal multiplexer of your choice. For a cheat sheet of screen visit [this](https://gist.github.com/jctosta/af918e1618682638aa82) page. This way you'll have better session/terminal management capabilities than with plain terminal. Following are some useful commands:
     - `screen -S session_name` //Starts a screen session.
     
     - `ctrl+a c` //Key combo to create a new terminal in current screen session.
     
     - `ctrl+a 3` //Takes you to 4th terminal in present session, index starts at zero.

27. Give it execute permissions and execute:
     - `sudo chmod +x cuckoo_install_subpart.sh`
     
     - `sudo -u cuckoo_install_subpart.sh`

29. Source changes made by above script to .bashrc
     - `source ~/.bashrc`

31. Setup and enter a python virtual environment, this is where you will install and run cuckoo. All upcoming commands will need to be run inside this virtual environment unless stated otherwise.
     - `mkvirtualenv -p python2.7 cuckoo-venv`

33. Now upgrade the pip and setuptools in this virtual environment.
     - pip install -U pip setuptools

35. Finally install cuckoo in the virtual environment.
     - pip install cuckoo

37. At this point, you have the tool finally on your system but before we can use it we need to setup the tool.

39. We need to setup a virtual machine, let us assume a windows virtual machine and for the sake of simplicity and keeping the setup light let us consider windows 7. The good thing is you can get an iso directly from cuckoo. We will install genisoimage and then mount the downloaded windows 7 iso as read only.
     - `sudo wget https://cuckoo.sh/win7ultimate.iso`
     
     - `sudo apt install genisoimage`
     
     - `sudo mkdir /mnt/win7`
     
     - ``sudo chown `myusername`:`myusername` /mnt/win7/``
     
     - `sudo mount -o ro,loop win7ultimate.iso /mnt/win7`

41. Now we need something to create and manage the VMs with, luckily we have vmcloak a python package built for programmatic handling of VMs allowing for some cool automation. Let us install it.
     - `pip install -U vmcloak`

43. Initialise a Host only network inside cuckoo VM for analysis VMs.
     - `vmcloak-vboxnet0`

45. Setup specification for the VM
     - `vmcloak init --verbose --win7x64 win7x64base --cpus 2 --ramsize 2048`

47. Create a clone of it.
     - `vmcloak clone win7x64base win7x64cuckoo`

49. With vmcloak you can also choose the software you want to install in your VM, as it is for analysis it will be good to have stuff like internet explorer, adobe reader etc. For this you can list the available install options, not all work, and install the as per your need.
     - `vmcloak list deps`
     
     - `vmcloak install win7x64cuckoo ie11 adobepdf dotnet java pillow flash vcredist wallpaper`
     
     - If you want to analyse malicious documents you'll need to install Microsoft Office (Obviously) on the analysis VM.
     
     - **THIS PROCESS APPEARS TO BE SUPER SENSITIVE TO NETWORK ISSUES PLEASE USE A RELIABLE NETWORK, ONCE ITS MESSED UP YOU MAY NEED TO START FROM STEP 24 WITH A DIFFERENT CLONED VM NAME OF-COURSE.**

51. If the above step goes fine, its time to take snapshots of your analysis VM and assign it an IP for the vboxnet0. the reason we need this is because once a malware runs inside such a VM using it again becomes a hazard and might pollute your future findings. A snapshot will save the VM's known clean state and for next analysis use it thus ensuring un-polluted results. The other reason is, if you want to run/analyse multiple samples side by side, having more snapshots of this environment will help cuckoo to spin multiple VMs of this type and analyse them simultaneously. For this tutorial we will just make one snapshot as my current processor/ram may not be able to handle multiple VMs at the same time.
     - vmcloak snapshot --count 1 win7x64cuckoo 192.168.56.101

53. List VMs you have, should show you the one we created:
     - vmcloak list vms

55. Initialise cuckoo, download community signatures and add VMs to cuckoo.
     - cuckoo init
     
     - cuckoo community
     
     - while read -r vm ip; do cuckoo machine --add $vm $ip; done < <(vmcloak list vms)

57. Enable IPv4 forwarding on the "vboxnet0" interface as well as the NAT interface for internet access.
     - sudo sysctl -w net.ipv4.conf.vboxnet0.forwarding=1
     
     - sudo sysctl -w net.ipv4.conf._enp0s8_.forwarding=1

59. Time to setup some iptable rules:
     - sudo iptables -t nat -A POSTROUTING -o _your network interface name_ -s 192.168.56.0/24 -j MASQUERADE
     
     - sudo iptables -P FORWARD DROP
     
     - sudo iptables -A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
     
     - sudo iptables -A FORWARD -s 192.168.56.0/24 -j ACCEPT

61. Your basic cuckoo installation is complete. Now let me show you how you can start cuckoo after a reboot of your machine.

63. Entering the python virtual environment.
     - source /home/`myusername`/.virtualenv/cuckoo-venv/bin/activate

65. Starting Cuckoo rooter.
     - cuckoo rooter --sudo --group `myusername`

67. Starting cuckoo. Press ctrl+a c to open a new terminal in screen, enter the virtual environment as instructed in the previous step.
     - cuckoo -d //-d is for enabling debug output, you may exclude this flag

69. Starting cuckoo web. Press ctrl+a c to open a new terminal in screen, enter the virtual environment as instructed in the previous step. Here ip\_address refers to the ip of the host only network on the cuckoo VM(not analysis VMs) ie. the one that is accessible from your main host system on which this entire thing is running.
     - cuckoo web --host <ip\_address> --port <some port>

71. **WHEN CREATING A NEW SCREEN SESSION OR TERMINAL YOU WILL HAVE TO ACTIVATE THE PYTHON VIRTUAL ENVIRONMENT EVERY TIME.**

73. At this point you should have a basic cuckoo installation, up and running. It will work on samples, most of the stuff will work out of the box. For my personal needs I want to install volatility, it will allow cuckoo to run pre-selected set of volatility plugins on analysis VM memory dump and will give more details into the malware actions. Lets go! "for vol git clone into .cuckoo then setup build and install there"

75. Press ctrl+a c to open another screen terminal then activate your python virtual environment, git clone volatility into .cuckoo in your home, then in it run the build and install commands as shown.
     - source /home/<username>/.virtualenv/<venv\_name>/bin/activate
     
     - cd /home/<username>/.cuckoo/
     
     - git clone https://github.com/volatilityfoundation/volatility.git
     
     - cd volatility
     
     - python setup.py build **//MAKE SURE YOUR VIRTUAL ENV IS ACTIVE**
     
     - python setup.py install

77. Now let us enable volatility integration in cuckoo.
     - nano /home/<username>/.cuckoo/conf/processing.conf
     
     - change to "enabled = yes" under "\[memory\]"
     
     - nano /home/<username>/.cuckoo/conf/cuckoo.conf
     
     - change to "memory\_dump = yes"
     
     - nano /home/<username>/.cuckoo/conf/memory.conf
     
     - change to "guest\_profile = Win7SP1x64" under "\[basic\]"
     
     - Enable plugins you want to use, I will use the default enabled ones for now.

79. This should complete the process, Reboot the system, start vboxnet0, start cuckoo rooter, cuckoo itself and cuckoo web component. Visit the page and test it out!
     
     - screen -S session\_name
     
     - source /home/<username>/.virtualenv/<venv\_name>/bin/activate
     
     - vmcloak-vboxnet0
     
     - cuckoo rooter --sudo --group <username>
     
     - ctrl+a c to start new terminal in screen session.
     
     - cuckoo -d
     
     - ctrl-a c
     
     - cuckoo web --host <ip accessible from base machine> --port 8080
     
     - Visit the ip from browser on host OS. It should be working.

## Usage

The user interface is fairly simple. You are greeted with a dashboard as can be seen below:

<figure>

![](images/sc_u1.png)

<figcaption>

Cuckoo Dashboard

</figcaption>

</figure>

You can submit Hashses/URLs and cuckoo will analyse them. You can definitely upload malware samples as can be seen. The recents tab will show a summary of recent analysis Items as shown:

<figure>

![](images/sc_u3.png)

<figcaption>

Recents Page view (Some stuff Redacted)

</figcaption>

</figure>

Pending page shows the pending tasks and search in our case will not work as we have not installed Elastic.

<figure>

![](images/sc_u4.png)

<figcaption>

Pending Page view

</figcaption>

</figure>

When you click on Upload file area on dashboard it prompts you to select a file. Once that is done it will present you analysis options as shown below:

<figure>

![](images/sc_u5.png)

<figcaption>

Analysis Options

</figcaption>

</figure>

I usually set timeout to 600 seconds but when doing bulk file analysis you might wanna fine tune it. Also make sure memory dump option is enabled for volatility to do its magic. Once submitted it takes you to this page. Even if the page shows completed wait a little as by completed it means the analysis completed now its processing the data generated during analysis and preparing report.

<figure>

![](images/sc_u6.png)

<figcaption>

Tasks View

</figcaption>

</figure>

You can check the recent analysis section either via Recent page or at the bottom of the dashboard as shown:

<figure>

![](images/sc_u8-1.png)

<figcaption>

Recent View

</figcaption>

</figure>

Now you can click on the file/hash/url and explore the output generated by cuckoo as shown below:

<figure>

![](images/sc_u9.png)

<figcaption>

Results View

</figcaption>

</figure>

This page you can explore on your own. The headings are on left and corresponding results on right. You can view Volatility results in the VM Memory Dump section. This concludes the installation and usage of cuckoo. **BEWARE: AS IS THE CASE WITH ANY AUTOMATED ANALYSIS SYSTEM, CUCKOO CAN NOT ANALYSE EVERYTHING ACCURATELY. SOME CONFIGURATION CHANGES CAN IMPROVE THE ACCURACY BUT A MANUAL LOOK IS ALMOST ALWAYS A GOOD IDEA, DEPENDING ON HOW DEEP OF ANALYSIS YOU NEED YOU SHOULD GO AHEAD AND ANALYSE THE MALWARE MANUALLY. IN CASE OF MALWARE WITH ANTI-ANALYSIS CAPABILITIES CUCKOO MIGHT MISS SOMETHING IMPORTANT AND THEREFORE SHOULD NOT BE RELIED UPON FOR DETAILED INSIGHTS. IT IS GOOD FOR GETTING A HEAD START AND GENERATING LEADS TO FOLLOW ON MANUALLY. THAT SAID, IT IS A GREAT TOOL AND WILL HELP REDUCE TIME TAKEN FOR ANALYSIS.**

## ISSUES AND REMEDIATION

Obviously I had issues while installation, some because I am naive (sometime?) some because of the underlying systems. Lets look at them and see how I remediated them.

**Network Card in Cuckoo VM not showing up/ showing up with an IPv6 IP only:** I configured a 2nd Host Only network adapted on my cuckoo VM so as to expose the cuckoo web page to my host system, rather than setting up routing for the NAT network adapter. This card unfortunately does not show up after a reboot. Solution:

- sudo ifconfig <network interface name> up

After this it did show up but with only a IPv6 ip, even though I specifically configured Virtual Box Host Only network vboxnet1 with IPv4. Solution:

- sudo dhclient -r <network interface name>

- sudo dhclient <network interface name>

This solved the issue for me.

**DNS Name resolution Issue:** On Cyber Sec twitter you'll find whenever there is an outage someone somewhere will blame DNS, here we will blame it too but in a different way. So this is something specific to ubuntu I feel or maybe systemd-resolver (comments with details appreciated) where whatever name server you put in the resolv.conf file get reset to 127.0.0.53 on reboot/startup. Its some systemd-resolver thing, without going into too much detail here is the solution:

- sudo nano /etc/resolv.conf

- add "nameserver 8.8.8.8" (choose whatever you like)

- sudo apt update

- sudo apt install resolveconf

- sudo nano /etc/resolvconf/resolv.conf.d/tail

- add "nameserver 8.8.8.8" and save obviously.

What this does is updates the resolve.conf by attaching "nameserver 8.8.8.8" at the end (that is why tail). If you edit the head file in that directory it may get overwritten with whatever the other application is feeding resolv.conf with. Now your system should work fine.

The Mysterious Issue with m2crypto: My initial run after setup and integration of volatility ran fine, all plugins were running fine. Then I got a call from someone who wanted me to present the setup and its capabilities to someone. As is always the case, the setup broke that night and the issue was with m2crypto, I removed it with pip and installed it again, the specified version(in cuckoo install guide) could not be installed, so i installed the latest one but no luck. Other things were working so I said enough for tonight we will YOLO it when presenting. Next morning 10 minutes before the meeting I tried to run it once more and it worked.. all fine... I DO NOT KNOW WHAT I DID TO MAKE IT WORK OR IF I DID ANYTHING AT ALL... I smiled and went ahead with the meeting. I know this does not help but just wanted you to know. I wish none of you face this issue.

**FIN.**

Thats all folks, maybe in future you'll see more of cuckoo here especially now that a cuckoo version based on Python3 is in work(or completed, depending on when you read this), also I might add more article for integration with other tools or configuration improvements. Until next time, Stay Hip and Hack the Planet!

**Thanks to github account OpenSecureCo for a detailed list of commands to follow, I made some changes as an when required but thats a lot. Check them out [here](https://github.com/OpenSecureCo).**
