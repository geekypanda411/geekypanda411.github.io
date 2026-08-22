---
title: "Really SUDO?"
date: 2019-10-19
categories: 
  - "new-vulnerabilities"
tags: 
  - "1"
  - "bash"
  - "cve-2019-14287"
  - "geek"
  - "hacking"
  - "kernel"
  - "linux"
  - "sudo"
  - "terminal"
  - "troubleshooting"
cover:
  image: "images/maxresdefault.jpg"
---

So Here we are with a recently found bug given the CVE-2019-14287 and relating to SUDO. I hear you screaming already and who wouldn't after all it's SUDO we are talking about! The program that is an integral part of the Linux System Security Architecture. But what if  I told you "Don't worry, It's not that big of a deal!" would you believe? Let's See...

**The Problem**

So in simple terms this bug allows someone to execute certain application with root privileges using SUDO even if they are not allowed to do so according to the configuration. But this in only possible when SUDO is configured in a specific way.

**The Reason**

This all happened because of improper handling of UID parameter which can be specified using _**\-u#<UID No of User you want to execute as>,**_ Ideally if any one would pass -1 onto this parameter it would have replied with invalid UID but a what actually happens is that SUDO still interprets -1 as 0 thus allowing code execution on behalf of root. Also because no user exists with a UID -1 therefore no password request is initiated. This happens only when in the /etc/sudoers file the configurations uses "ALL" keyword for specifying what users the given user can execute as. Such a configuration line would look something like this.

**username ALL=(ALL) /path/to/executable**

this basically means that the user with username "username" is allowed to run SUDO in "ALL" shells and as "ALL" users but only to execute the shown file. The configuration can vary depending on the type of control needed as we will see soon.

**The Solution**

Frankly, update SUDO to version 1.8.28, But if for some reason you have to delay that then check your /etc/sudoers file and for the time being avoid using "ALL" keyword for defining what users a given user can execute as.

**And Now The Demo, through screenshots though :-(**

1. Verifying SUDO version.![Screenshot from 2019-10-19 06-22-57](images/screenshot-from-2019-10-19-06-22-57-e1571486912911.png)
2. Add another user with username geekypandatales and password test.![Screenshot from 2019-10-19 06-26-20](images/screenshot-from-2019-10-19-06-26-20-e1571487061975.png)
3. Stock sudoers file.![Screenshot from 2019-10-19 06-27-43](images/screenshot-from-2019-10-19-06-27-43-e1571487224867.png)
4. Trying to read /etc/passwd with this sudoers file.![Screenshot from 2019-10-19 06-28-31](images/screenshot-from-2019-10-19-06-28-31-e1571487396479.png)
5. Modifying the sudoers file to let geekypandatales use "ALL" shells and execute cat as any user except root.![Screenshot from 2019-10-19 07-14-02](images/screenshot-from-2019-10-19-07-14-02-e1571487684784.png)
6. Trying to run cat as root using SUDO with this new sudoers config.![Screenshot from 2019-10-19 07-34-13](images/screenshot-from-2019-10-19-07-34-13-e1571487802730.png)
7. Trying using the method described above.![Screenshot from 2019-10-19 07-34-55](images/screenshot-from-2019-10-19-07-34-55-e1571487939283.png)
8. Trying to execute some other binary.![Screenshot from 2019-10-19 07-35-24](images/screenshot-from-2019-10-19-07-35-24-e1571488025887.png)

Don't worry about the shadow file part you already know the password. Now as you see the programs that can be executed with root privileges this way need to be specifically mentioned in the sudoers file or an "ALL" would do in place of a path to binary. Thus how big of an issue this bug will be for you completely depends on how you have configured your sudoers file and if you have updated or not. Please Do!
