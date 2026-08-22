---
title: "smbmap --usage &amp;&amp; smbclient --usage"
date: 2019-06-14
categories: 
  - "usage"
tags: 
  - "bash"
  - "cli"
  - "geek"
  - "hacking"
  - "kali"
  - "linux"
  - "terminal"
  - "virtual-machine"
---

smbclient is an extremely useful application which makes navigating through shares swift and easy IF YOU KNOW HOW TO USE IT! So a day back I came across an old windows xp machine which had one of the shares exposed, It was running an smb service and therefore there were other more violent ways of looking around its file system.

At this point I was just doing a mental exercise about how would I navigate through shares without exploiting any vulnerability other than the lack of authentication. That is when I realized, I had forgot how to actually do it so here is a post.

```
smbmap -u username -p password -H
```

or

```
smbmap -H
```

This will check for available shares and if the username:password pair allows you to access them. If you supply no username :password then it will check for share permissions for non authenticated users.

This can be done using smbclient as follows:

```
smbclient -L
```

This will show you all the shares available via smb on the machine with . from their you can choose the share you want to access, obviously you will need credentials.

```
smbclient -L //10.10.10.10/share_name -U username
```

This will prompt for a passwords, enter it and you will have access ti files on that share folder. That's the minimum you need, look around in man pages.
