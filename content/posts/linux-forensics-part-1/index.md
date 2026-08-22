---
title: "Linux Forensics Basics"
date: 2021-12-19
categories: 
  - "linux-forensics"
tags: 
  - "bash"
  - "dfir"
  - "digital-forensics"
  - "encase"
  - "forensics"
  - "ftk-imager"
  - "geek"
  - "kali"
  - "kernel"
  - "linux"
  - "terminal"
cover:
  image: "images/7676dbe21203923f89fbae844f0739e6.jpeg"
---

Hello there everyone! December has been a different kind of beast, with multiple incidents and now the "log4j" vulnerability... to be more specific CVE-2021-44228. Won't talk about that today, maybe soon.

So, before we start with linux forensics, let us look at forensics in general.

> _belonging to, used in, or suitable to courts of judicature or to public discussion and debate_
> 
> Merriam-Webster

Forensic Science is the application of science to criminal and civil laws, mainly—on the criminal side—during criminal investigation, as governed by the legal standards of admissible evidence and criminal procedure. Basically the act of deducing information relevant to an investigation from evidence in ways prescribed by the relevant over seeing authority.

Now depending on what type of evidence you are working with the type of forensics you need to apply changes. If your evidence is electronic in nature you'll perform digital forensics which aims towards answering questions such as but not limited to:

- Who owned this piece of evidence?

- Who was in possession of it at the time of incident?

- Who was actually controlling it at the time of incident?

- What actions were performed on the evidence and by the evidence during the time frame relevant to investigation?

- What is and was on the evidence during the time frame relevant to the investigation?

I can keep on listing the questions and the list would never end because for each investigation the questions are different and the deeper the investigator goes the harder the questions get, not just to answer but to create as well.

A predefined set of questions will only get you so far. That is the reason why investigators need to have an analytical mind with a pinch of irrationality because not everything(yes, its not always humans or living organisms, you forgot about Skynet?) that causes an incident is rational. An investigator needs to be logically illogical(this statement isn't logical right?) and open to new thoughts. But don't take my word for it, I technically have no authority on the topic "How to be an investigator" but I certainly have thoughts.

**Also BIG WARNING, if you are the kind of investigator or working on the kind of case where the evidence you deal with is to be used in the court of law or has serious impact please, please, please don't just rely on this article. I am a mere mortal with not enough knowledge to quench my own thirst, do your homework and find more reputable sources for this type material of material. I hear SANS has some really good stuff on this topic also they are not the only one, find out your self and if you feel like sharing do tell me in the comments or on twitter.**

Now that's out of the way lets look at the actual topic "Linux Forensics", GNU Linux(and other \*nix based OSs) track you and your activities, they don't send it back to their overlord like some other operating systems we know(uhh Google's Android, Microsoft's Windows etc.) but they do track you and to be honest for your own good, that is If you are the legitimate owner/user of that system(are you though?).

This tracking in some cases also helps the system function smoothly, provide protection against data loss because of unexpected shutdowns and more often than not helps the legitimate user determine the state of their system, if it is compromised, if something is wrong with the installed packages or if some legitimate user is betraying your trust.

This metadata(data about data e.g the time a mail was sent but not the contents of the mail and so on) can help an investigator find reason and logic in a pile of 0's and 1's These breadcrumbs an investigator can follow are basically called digital artifacts which when put together in the right way can support a hypothesis and bring forward new paths an investigator can take to continue his/her investigation.

Today we are going to look at some basic digital artifacts found on linux systems, these can help you make sense of the events, point fingers in the right direction and answer questions about the incidents. **Just remember, this is basic stuff and fairly easy to manipulate so always take your findings with a pinch of salt, also always try to corroborate the information you get from one source with another if you can.** Lots of disclaimers in here but lets move on.

There are multiple ways to do it depending on how serious your investigation is. You can just do this on a running system but that in terms of technicality is not the right way because as the system under investigation is running a million things that are relevant to investigation can change. The logs may get overwritten, the ip addresses may change or in extreme cases the system may just self destruct itself.. who knows, its the era where we have events like "Colonial Pipeline Hack" and USBKillers if you are serious about the investigation you'll have to consider the worst possibilities and plan accordingly.

So what's the right way? **AGAIN DISCLAIMERS THIS IS NOT THE MOST ACCURATE WAY AND YOU'LL HAVE TO TAKE PRECAUTIONS DEPENDING ON THE SERIOUSNESS OF YOUR INVESTIGATION AND ITS IMPACT.** But back to the point, you'll have to preserve the state of the evidence which means the contents of the disk, ram and other stuff depending again on the seriousness of your investigation.

We however will only look at disks as preserving and analysing data(and metadata) present in ram is complex and as of now I am not qualified to talk about it, plenty of other resource out there just google something like "Memory Forensics" and you'll be good to start.

Let us consider a scenario, where you are tasked with performing digital forensics on one of your company workstations(with Some GNU Linux distribution based on debian as the OS) which was acting strange and is thought to have been compromised/hacked. The workstation was brought to you in a switched of state and they want to know what's wrong with it? The contents of RAM are already gone and all you have is the data present on the disk in the workstation and the logs available on the network devices it was attached to. Assuming an environment with no SIEM/SOAR/EDR/XDR etc this is for the time being all you have. Let us begin:

The first thing is accessing the drive, but if you just yank it out of the workstation and plug it into your analysis machine there are chances your machine in the process of setting the drive up may just tamper with something that could have been an important lead and most certainly the courts will not accept this disk as an evidence. So what do you do? You can and should get a [write blocker](https://www.cru-inc.com/data-protection-topics/write-blockers/). A write blocker is a piece of hardware which acts as a guard and only allows your analysis machine to read data from the disk and physically prevents all write attempts thus preventing you from unknowingly contaminating your evidence. Depending on the write blocker you use you'll have to set it up and we are not going into detail regarding that.

Good, now we can read off of the disk, what next? Well using that disk directly in your analysis is also not a good choice because irrespective of its type(HDD or SSD) there are chances it might fail in the process and the chances increase the longer you use the disk directly. So your best option is to image the drive using something like FTK Imager(Free), Encase(Will Cost you your Kidney and then some) or if you are savy enough just the "dd" command in linux there are other options as well but the legal community usually roams around FTK Imager and Encase. The details for the process depend on the tool and we won't cover them here, lots of great articles out there including the documentation for the respective tools(in short Read the Ducking Manual). Once you image the drive you'll have to verify the hash of the image with that generated for the drive, both FTK Imager and Encase can do this for you.

Once the hashes match and the image is verified, ideally you should seal the original disk and also maintain a evidence log detailing at least who has accessed the disk for what purpose, when and a hash of the disk, you can think of more information to log depending on your need. As long as the hash of the disk remains the same and your evidence logs do not smell fishy you should be good to go(**DEPENDING ON THE SERIOUSNESS OF THE INVESTIGATION**).

Also, every time you copy the disk image you have to re-verify the hash value and ensure it matches the original hash value generated for the disk. If it does not match, well good luck doing it all over again because now this image is not an exact replica of the disk to be used as an evidence.

**Mounting an Image**

Now you have reached the point where you can think of mounting the disk image onto your analysis machine and even now it is recommended that you mount it as read only because in most cases there is no point in writing to it and it will just increase the chances of some random system service or application contaminating it. This on linux is a bit complicated as full disk images contain partitions that may have different file systems. To do this we'll make use of a tool called kpartx(Not the only tool and not the best tool for every disk image format, here we will consider a raw format disk image for other you can refer to [this article](https://dfir-scripts.medium.com/forensic-mounting-of-disk-images-using-ubuntu-20-04-fe8165fca3eb) which I think has some great details) which can be installed and used with the help of following commands:

**sudo su** #_To become root as the tool requires to be installed as root and then to be run as one._

**apt install kpartx** #_Installs the tool and dependencies if any_

**file /path/to/disk/image.raw** #_To get more information, the file may have a .img extension which is mostly ok but there are some proprietary image formats that use this extension as well so be careful about what the source is for your disk image._

**fdisk -l /path/to/disk/image.raw** #_To get even more details regarding the file systems and partitions on the disk image._

**kpartx -l /path/to/disk/image.raw** #_This will show you the partitions in the disk image and the first column tells you the device names(usually under /dev/mapper) that will be created if we add these partitions._

**kpartx -a -v /path/to/disk/image.raw** #_This will add the partitions to device names mentioned above. -a is for adding the partitions and -v is for verbose._

**ls -lah /dev/mapper** #_This will show you the added partitions with above mentioned names._

**mkdir /mnt/NameForPartition** #_Creates a mount path for the partition you want to mount_

**mount /dev/mapper/DeviceNameForPartition /mnt/NameForPartition -o ro** #_This finally mounts the partition to the created folder. The "-o ro" part tells mount to mount this as read only._

Now you have successfully mounted a partition from the disk image of the evidence disk. Let us assume that the workstation had one single partition with all user data as well as OS related data on it. This is not that far fetched and is default configuration on most linux installs. Also let us assume the path you mounted it to is /mnt/edMainPart (for evidence disk main partition). This path will now act as the root path for the evidence disk data so folders like /var/log on the workstation will be accessible from /mnt/edMainPart/var/log similarly for others as well.

**Forensic Artifacts**

Now we can start going through system information and acclimatise ourselves with the system that was once running on the workstation.

**1) OS Release Information:** Informs you about the Name, Version, Code Name and maybe some support URLs. Below is the command that you can use

_cat /mnt/edMainPart/etc/os-release_

<figure>

![](images/cat_os_release-edited-1.png)

<figcaption>

Reading os-release

</figcaption>

</figure>

**2) Timezone:** This may not appear important but the linux system you are performing forensic analysis on may not always have the same timezone as your analysis machine and therefore the timestamps in various logs may not be accurate when assumed to be of your timezone. This mistake can cost you the entire investigation and believe me(been there, done that!) the effort it will take to correct this mistake will eat a lot of your useful time.

_cat /mnt/edMainPart/etc/timezone_

<figure>

![](images/cat_timezone.png)

<figcaption>

Timezone Information

</figcaption>

</figure>

**3) Hostname:** It helps to know the exact given hostname of the machine for later reference when going through logs.

_cat /mnt/edMainPart/etc/hostname_

<figure>

![](images/cat_hostname.png)

<figcaption>

Hostname of Machine under investigation

</figcaption>

</figure>

**4) Interfaces:** It contains information related to network interfaces that were present on the machine when it was last in a turned on state.

_cat /mnt/edMainPart/etc/network/interfaces_

![](images/cat_interfaces.png)

**5) Hosts:** This file contains information about local DNS assignments.

_cat /mnt/edMainPart/etc/hosts_

![](images/cat_hosts.png)

**6) Resolv.conf :** Contains information related to DNS server being used to resolve DNS queries.

_cat /mnt/edMainPart/etc/resolv.conf_

**7) Dnsmasq.conf :** Contains information related to DNS forwarder and DHCP server if implemented on the machine being analysed.

_cat /mnt/edMainPart/etc/dnsmasq.conf_

**8) wpa\_supplicant :** Contains information about access points the system has been set to auto-connect to, it can provide information useful for determining places visited by the system under investigation. This file will only be usefull if the system you are analysing has WiFi functionality.

_cat /mnt/edMainPart/etc/wpa\_supplicant/\*.conf_

**9) passwd & shadow Files:** Let us start with the passwd file, you'll find it in:

_/mnt/edMainPart/etc/_

![](images/cat_passwd.png)

This file will not have the password hashes, but will have all the accounts present on the linux system. As you know, not all accounts are created equal and therefore you'll see a lot of accounts here which don't belong to actual users but are used by daemons/services to perform their respective actions. We won't go deep into what each part of the passwd file means but if you just want to get the list of accounts that belong to user usually it is a good idea to pipe the file into grep and search for common shells like bash and zsh. This is a basic version of that command and will need tinkering to get the best results:

_cat /mnt/edMainPart/etc/passwd | grep /bin/bash_

![](images/cat_passwd_grep_bin_bash.png)

Moving on to the shadow file, it contains the actual password hashes along with the salt used and an indicator for the hashing function used. You can use this to get account password hashes and them run them bruteforce them or run dictionary attacks. you'll find this file in:

_/mnt/edMainPart/etc/_

![](images/cat_shadow.png)

**10) groups & sudoers Files:** Both the files are found in:

_/mnt/edMainPart/etc/_

![](images/cat_groups.png)

This file will give you a list of groups present in the system being analysed.

The sudoers files is more important as it will tell you which users are allowed to do sudo and allow them execute commands as root. All you have to do is:

cat /mnt/edMainPart/etc/sudoers

![](images/cat_sudoers.png)

**10) Auth logs :** These are one of the most important logs on a linux system. These can provide you with information regarding SSH authentication attempts, when a user escalated to root using sudo etc. You can access them by using:

_/mnt/edMainPart/var/log/auth_.log

![](images/cat_auth_log.png)

**11) WTMP/BTMP:** These files contain information regarding logins. **Successful logins for which an interactive session was created** are mentioned in **WTMP** while the failed ones are mentioned in **BTMP**. It has time stamps for the beginning and the end of the session, ip address from where the connection came, the duration for which it was active, the username of the account this session was for and the session terminal ID. Directly opening them as text files will present you with a lot of "gibberish" so it is better to use this command to get a clean list view:

_last -f /mnt/edMainPart/var/log/wtmp_

![](images/last_f_wtmp.png)

_last -f /mnt/edMainPart/var/log/btmp_

![](images/last_f_wtmp_btmp.png)

**12) fstab File:** This file contains information regarding disks attached or mounted to the systems, their mount options, mount path, file system etc.

_cat /mnt/edMainPart/etc/fstab_

![](images/cat_fstab.png)

**13) CRON Jobs:** These are similar to scheduled tasks in windows and more often than not are used as a persistence mechanism by attackers. A periodically running cron job to execute a malicious binary or start a malicious connection, the possibilities are endless. To look into the system level cron jobs you can check the crontab file in etc/ directory as shown below:

_cat /mnt/edMainPart/etc/crontab_

![](images/cat_etc_crontab.png)

If you see the output of above command, you'll notice a lot of "anacron" entries. The thing is cron assumes that your system will be kept running which for servers is fine but for personal systems or workstations it is not. For these systems "anacron" paves the way. In cron if a machine is not running on time of a scheduled job then it will skip it entirely, but anacron first checks for timestamp of the job then decides whether to run it or not and if its timestamp is >=n(n is defined number of days) then runs it after a specified time delay. With "anacron" present we need to check two more files:

_cat /mnt/edMainPart/etc/anacrontab_

![](images/cat_etc_anacrontab.png)

The output of this command mentions items like "cron.daily", "cron.monthly" and "cron.weekly" which are directories in etc/ that actually contain the script/binaries which are to be run with respective frequency. Look into their content to determine if a persistence mechanism has been placed as a cron job by an attacker or if the system you are investigating the hard drive of is scheduled to delete some piece of evidence.

![](images/cat_var_spool_anacron_dwm.png)

The other set of files is in _/mnt/edMainPart/var/spool/anacron_, these will give you the timestamp for each category of jobs i.e. basically the last time they were executed. you can check them as shown:

![](images/cat_var_spool_anacron_dwm-1.png)

![](images/ls_cron.daily_.png)

Another good place to look is _/mnt/edMainPart/var/spool/cron/crontabs/<username>_ where user specific cron jobs are stored.

![](images/ls_spool_cron_crontabs.png)

**14) Bashrc and Profile Files:** Presence of these files is dependent upon the type of shell used on the system being analysed for our case we will assume that the machine we are investigating had "bash", for other shells please check their relevant documentation.

You can find both these files ".bashrc" and ".profile" in a users home directory. These files contain commands which are executed every time a shell is started, a perfect place to set up persistence right under the nose of a user. Read the contents of these files carefully to determine if they have something interesting for you or not.

_cat /mnt/edMainPart/home/<username>/.bashrc_

![](images/cat_bashrc.png)

_cat /mnt/edMainPart/home/<username>/.profile_

![](images/cat_profile.png)

**15) Private SSH keys:** SSH key based authentication (which should be the only one you use) uses a public key and a private key to authenticate a user to a system. In such a system, private key security becomes critical as it can allow anyone in possession of it to authenticate as you. You can search for .pem files or search in files for

```
-----BEGIN ENCRYPTED PRIVATE KEY-----
```

and

```
-----END ENCRYPTED PRIVATE KEY-----
```

or

```
-----BEGIN PRIVATE KEY-----

and

-----END PRIVATE KEY-----
```

or you can refer to [this](https://www.rebex.net/sftp.net/features/private-keys.aspx) site to see various different type of examples and craft your own regex pattern(I am not good at it so I'll let you do it). Not the best way to do it but a simple google search may get you better results.

**16) Authorized SSH keys:** There is a list of public keys in _/mnt/edMainPart/home/<username>/.ssh/authorized\_keys_ the private keys corresponding to which are authorized to connect to that particular system as that particular user. It can be an important source of information and also help you see if any unknown public keys were injected into it or not. Presence of unknown public keys can indicate a compromised system and essentially a backdoor into it.

**17) VIM info:** VIM is a powerful command line text editor which is available in most of the distributions and if you know enough about it you can edit files at amazing speeds. Because of its availability attacker's often use vim to edit files on a compromised system. To see what was edited and a lot of other information you just have to read contents of .viminfo file as shown below:

_cat /mnt/edMainPart/home/<username>/.viminfo_

With all that information all you need to do now is analyse it and derive conclusions relevant to your investigation.

That's all for this article folks, I hope this helps you. As always take care and Hack the planet!
