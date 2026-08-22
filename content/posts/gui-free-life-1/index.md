---
title: "GUI Free life Linux"
date: 2020-03-09
tags: 
  - "bash"
  - "geek"
  - "kernel"
  - "linux"
  - "system"
  - "terminal"
  - "troubleshooting"
  - "wi-fi"
  - "wifi"
cover:
  image: "images/screenshot-from-2019-10-19-07-35-24-e1583739566646.png"
---

Suppose all you have is a Linux distro with no GUI and there is no way to put a GUI on that system, what will you do then? Navigating directories making files etc. is easy and common but what about other things? what about taking care of networking? what about wireless networking? What about listening to music or even browsing? Let's see our options but first some basic stuff!

# Content Listing

"_**ls directory**_" lists contents of a directory or can be used to check presence of a file by putting file name in place of directory. "_**\-l**_" flag gives output in detailed list format, "_**\-a**_" shows hidden files too, "_**\-h**_" shows file sizes in human readable format.

# Navigating Directories

"_**cd directory\_to\_change\_to**_" changes user's current directory to the requested one, "_**cd ..**_" takes user one directory level out. "_**cd**_" would take the user to his/her home directory if set.

"_**pwd**_" shows the present working directory the user is in.

"_**mkdir directory\_to\_be\_made**_" makes a directory.

# File & Folder Operations

"_**touch file\_to\_be\_created**_" creates a file with specified name.

"_**mv source\_location destination\_location**_" moves the specified content from source to destination. Can also be used for renaming "_**mv oldname newname**_". "_**\-u**_" flag moves specified content to destination only if the content in source is newer than that in destination, can be useful when dealing with backups and in scripting.

"_**cp source destination**_" copies specified contents from source to destination.

"_**cat file1 file2**_" concatenates both files and shows the content on terminal but is mostly used to read contents of files as "_**cat filename**_". For larger files use less as such "_**cat filename | less**_" for pagination.

"_**tail filename**_" shows last 10 lines of the file. "_**tail -f filename**_" attaches itself to the file and monitors for new additions, usually for viewing log files. Similarly there is "_**head filename**_" which shows starting 10 lines of the file.

"_**rmdir**_" Only removes empty directories, not very useful.

"_**rm filename**_" For deleting content. "_**\-r**_" flag for recursive deletion, "_**\-f**_" flag for force delete, "_**\--no-preserve-root**_" for when you feel like showing your Linux distro who's the boss \[WARNING: DATA LOSS MAY OCCUR, BE RESPONSIBLE!\]

# Command use History & Help

"_**ctrl+r**_" Pressing control and r together will start a reverse history search where you can type a part of command and it will show you the used commands matching that part.

"_**history**_" Shows last 1000(By Default) commands used on that system.

"_**man command\_name**_" Will show you a rather boring help page with all the flags, usage examples etc. Can be helpful if you don't remember a command.

# Update & Upgrade(For those who use apt)

"_**apt-get update**_" Update's package listing and not the packages themselves.

"_**apt-get upgrade**_" Update's packages excluding kernel and other critical elements.

"_**apt-get dist-upgrade**_" Update's every package.

"_**apt-get install package\_name**_" Installs the specified package from repositories.

"_**apt-get remove package\_name**_" Uninstall the specified package from your system.

"_**apt-cache search package\_name\_or\_a\_part\_of\_it**_" Search for a package, use this after "_**apt-get update**_".

Edit _**/etc/apt/sources.list**_ to add or remove repositories.

Now to the fun part...

# Networking

Let us begin with WIFI first and to discover the name of your interface just type "_**ip a**_" or "_**ifconfig**_" if you have net-tools installed.

Using "_**wpa\_supplicant**_" for connecting to WIFI access points.

**Step 1**: Create _**/etc/wpa\_supplicant.conf**_ with following data

```
network={
ssid="WIFI_AP_NAME"
psk="WIFI_AP_PASSWORD"
}

```

**Step 2**: Bring the wireless interface down and then back up using commands "_**ip link set wlan0 down**_" then "_**ip link set wlan0 up**_"

**Step 3**: Use this command for establishing the connection

```
wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant.conf -Dnl80211,wext

```

where "_**\-B**_" referes to running the daemon in background, "_**\-c**_" is for specifying the path to configuration file, "_**\-D**_" specifies the  driver to use, "_**nl80211**_" and "_**wext**_" are drivers.

**Step 4**: If for some reason you don't get an ip automatically run "_**dhclient wlan0**_".

Using "_**wpa\_cli**_"....

**Step 1**: In terminal type "_**wpa\_cli**_"

**Step 2**: Type "_**scan**_" once "_**CTRL-EVENT-SCAN-RESULTS**_" is received run "_**scan\_results**_", you will see SSID's and other information related to nearby networks.

**Step 3**: Type "_**add\_network**_", it will give you a number here let us assume it to be **11** then type "_**set\_network 11 ssid "SSID\_OF\_NETW\_YOU\_WANT\_TO\_CONNECT"**_" then enter "_**set\_network 11 psk "password"**_".

**Step 4**: Type "_**enable\_network 0**_" and viola!

**Step 5**: To save this configuration used in wpa\_cli type "_**save\_config**_" which will save it to the _**/etc/wpa\_supplicant.conf**_ file allowing the _**wpa\_supplicant**_ to connect to that network automatically on being started.

Now for Bluetooth...

```
Step 1: "hciconfig" #will show you the name of your blutooth device.
Step 2: "hciconfig hci0 up" #turning on the device
Step 3: "systemctl start bluetooth.service" #turning on bluetooth service
Step 4: "bluetoothctl" #It will open an interactive terminal for managing bluetooth connections.
Step 5: "power on" #to make sure device is powered on
Step 6: "devices" #if you want to connect to a known device
Step 7: "scan on" #if you want to connect to an unknown device
Step 8: "scan off" #when you get MAC_ID of target device
Step 9: "pair BT_MAC_ID" #Initiates pairing using PIN Verification on both devices.
Step 10: "yes" #Confirm PIN
Step 11: "trust BT_MAC_ID" #manually setting up trust between devices
Step 12: "connect BT_MAC_ID" #actually connecting to the device. You can exit bluetoothctl at this point and the connection will be preserved.
Step 13: "disconnect" #when you wish to disconnect.

```

Other than this look around in man pages of bluetoothctl for more detailed information.

# Fiddling With The IP

I personally don't like the new "_**ip**_" command that is replacing "_**ifconfig**_" but we need to stay with the times. Here I will show how to manually set IP, subnet mask, DNS etc from terminal using both "_**ip**_" and "_**ifconfig**_".

Using "_**ifconfig**_" to set a static ip temporarily...

```
ifconfig eth0 192.168.56.101 netmask 255.255.255.0 up #Sets up IP and Subnet Mask
route add default gw 192.168.56.1 #Sets Default gateway
echo "nameserver 1.1.1.1">/etc/resolv.conf #Sets DNS

```

Using "_**ip**_" to see ip address and route information...

```
ip addr show
ip route show

```

Using "_**/etc/network/interfaces**_" for configuring interfaces permanently...

To use DHCP change the contents of file to...

```
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp
iface eth0 inet6 dhcp

```

Configuring Static ip...

```
auto eth0
iface eth0 inet static 
  address 192.168.0.100
  netmask 255.255.255.0
  gateway 192.168.0.1
  dns-nameservers 4.4.4.4
  dns-nameservers 8.8.8.8
```

Also add the name servers used here to "_**/etc/resolv.conf**_" and then restart the networking service as following:

```
/etc/init.d/network restart #SysVinit systems
systemctl restart network #SystemD systems
```

Static IP configured!

# Some Entertainment?

Want to listen to music via terminal go ahead and  "apt-get install cmus" then "cmus". It has a vi type of interface and working. Look around in the man page and you'll be good to go.

Browsing media filled web on a terminal! Your experience may vary but anyone who wishes to enjoy internet the way developers want them to should stay away from this one although it's great for static pages etc. Go ahead and "apt-get install elinks" then "elinks" look around in the man page and you'll be ready to go. This is what "www.google.com" looks like in elinks!

\[caption id="attachment\_246" align="alignnone" width="800"\]![elinks\_example](images/elinks_example.png) elinks-www.google.com\[/caption\]
