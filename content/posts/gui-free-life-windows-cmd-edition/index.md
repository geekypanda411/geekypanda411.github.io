---
title: "GUI Free life Windows (CMD Edition)"
date: 2020-07-19
---

I know what you are thinking, Why? Windows has a perfect(sort of) GUI then why not use it and some of you might suggest PowerShell over cmd (I do too!) but with this post you'll see what options and alternatives you have both to the GUI as well as PowerShell.

**Content Listing**

"**_dir_**" similar to "**_ls_**" in Linux, lists the contents of a directory you are in. There are some important flags that can help you get more info out of this command.

"**_/?_**" This flag as you may guess shows help related to "**_dir_**".

"**_/Q_**" Lists the directory contents along with the name of the owner.

"**_/R_**" Also shows [alternate data streams](https://en.wikipedia.org/wiki/NTFS#Alternate_data_streams_\(ADS\)) related to a file.

"**_/S_**" Sort of like recursive listing, It will list content of the directory you are in as well as the content of sub directories.

So if you want to list everything in "C:\\Windows" along with alternate data streams and file/directory owner names:

```
dir /S /R /Q C:\Windows
```

**Navigating Directories**

"**_cd_**" Somewhat similar to linux, "**_cd_**" refers to change directory but when used without any argument, it behaves like "**_pwd_**" in linux. So if you want to see your present working directory in cmd:

**_cd_**

To change to some other directory simply specify the directory path after "**_cd_**". To go up a level in directory tree simply specify "**_.._**" as the argument.

"**_mkdir_**" & "**_rmdir_**" For making and removing a directory respectively. To remove a non empty directory you'll have to use "**_/S_**" flag. So for creating a test folder in C:\\Users:

`mkdir C:\Users\test`

**File Operations**

Creating a file in cmd is a bit more different compared to linux. "**_type nul > filename.extension_**" This command basically behaves similar to "**_cat > filename.extension_**" in linux, however it does not wait for your input and creates an empty file.

To copy a file simply use "**_copy_**":

`copy file_to_copy destination`

To move a file simply use "**_move_**":

`move file_to_move destination`

To view the contents of a file use "**_type_**":

t`ype filename.extension`

To delete a file use "**del**":

`del filename.extension`

To force delete a file use the flag "**_/F_**":

`del /F filename.extension`

**History & Help**

To view the list of commands used previously you can use "**_doskey /HISTORY_**".

For viewing help related information use "**_HELP_**" as:

`HELP command_name`

**Updates**

Obviously windows has no proper repository of compatible software other than the windows store which in my opinion is home to some of the most buggy software. There is however a large number of stable and great working software available on the store but for a power user most of the stuff there is simply not usable. There fore I will skip this part and move on directly to updating the entire OS from command prompt.

In windows, this task is handled by **wuauclt** and you can perform a basic update check and update as shown below:

To check for available updates:

`wuauclt /detectnow`

To download and Install avaialable updates:

`wuauclt /updatenow`

**Fiddling With The IP**

To see available network interfaces and their addresses use "**ipconfig**" as shown for detailed output or use **"netsh**":

i`pconfig /all`

`netsh interface ip show config`

To manually set an IP address, subnet mask and gateway:

`netsh interface ip set address "Name_Of_Interface" static 192.168.5.50 255.255.255.0 192.168.5.1`

To set the interface to use dhcp:

`netsh interface ip set address "Name_Of_Interface” dhcp`

To set DNS:

`netsh interface ip set dnsserver "Name_Of_Interface" static 8.8.8.8`

**Networking**

To see all the wireless access points your system has connected to use "**netsh**" as shown:

`netsh WLAN show profiles interface="Name_of_Wifi_Interface"`

To see WIFI driver related information:

`netsh wlan show drivers`

To see supported capabilities:

`netsh WLAN show wirelesscapabilities`

To see interface settings:

`netsh WLAN show interfaces`

To see the password for an access point you have connected to before:

`netsh WLAN show profile name="Target Profile" key=clear`

To connect to an Access Point you first need to add a profile for it which can be done as shown below:

`netsh WLAN add profile filename="xml_file_containing_connection_info" interface="Name_Of_Interface" user=current`

Actually connecting to an Access Point:

`netsh WLAN connect name=Profile_name ssid=ssid_of_access_point interface="Name_of_wireless_interface"`

Disconnecting:

n`etsh wlan disconnect interface="Name_Of_Wireless_Interface"`

Now to bluetooth, the situation with bluetooth is not good. Although I have never had the need of controlling my PC's bluetooth from a command line but options are always good and windows lacks options, atleast in this regard. So I'll be leaving this section, If you know of an easy way(not a script but a proper command like something with netsh etc.) do tell me in the comments!

That's It folks, as you can see command prompt is fairly capable but obviously It can't stand ground against PowerShell. I Hope this was useful, Keep Hacking!
