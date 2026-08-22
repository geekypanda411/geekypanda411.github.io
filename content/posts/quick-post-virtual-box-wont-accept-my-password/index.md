---
title: "Quick Post! Virtual Box won't Accept My Password!"
date: 2020-06-29
categories: 
  - "tricks"
  - "troubleshooting"
  - "virtualbox"
tags: 
  - "error"
  - "extension-pack"
  - "linux"
  - "vboxmanage"
  - "virtual-box"
  - "virtual-machine"
---

So I recently changed a lot of things on my personal computer and I will talk about them in future but right now I want to talk about an issue I had with virtual box.

After installing Virtual Box, I wanted to load an already saved VM so I downloaded the extension pack and when I tried to install it with GUI, It gave me an error as shown below:

```
The installer failed with exit code 1: [sudo] password for <UserName>: sudo: /usr/lib/virtualbox/VBoxExtPackHelperApp --stdout /tmp/VBoxExtPackHelper-<SomeRandomTextString>/stdout --stderr /tmp/VBoxExtPackHelper-<SomeRandomTextString>/stderr --elevated install --base-dir /usr/lib/virtualbox/ExtensionPacks --cert-dir /usr/share/virtualbox/ExtPackCertificates --name etc.etc.
```

Now, the error statement tells a lot. We can see that it is having problems accepting the password. So what we can do is bypass this altogether, by using the following command in terminal:

```
sudo VBoxManage extpack install <path to extension pack>
```

After this.. you'll have to restart virtual box and solved.
