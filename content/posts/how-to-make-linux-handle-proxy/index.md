---
title: "How to make Linux handle proxy!"
date: 2020-03-07
---

If you have used Linux, you know the proxy situation on Linux land... The only time a proxy solution works almost system wide is in Gnome DE and to be honest I personally don't like Gnome, it is resource hungry and sucks cpu cycles like a vacuum cleaner sucking dirt off a carpet.

Enter XFCE <3, I just love it! It's light, has lots of customization and feels snappy. But the type of network environment I am in requires constantly changing proxies and the best option XFCE provides in that regard is a two value drop down menu which either allows you to remove proxy or use a network provided script to set it up automatically. Sadly the networks i switch to and from don't provide one and therefore XFCE's proxy feature does not work for me, at all.

So I decided I'll go full terminal on the problem and identified a few key programs that i need proxy access for. Obviously the apt package manager, some cli programs and the browser. Luckily firefox allows setting proxy manually so that is out of the way.

Let us see how to set proxy for apt package manager: apt needs a separate file in **/etc/apt/** directory.

```
cd /etc/apt

nano apt.conf

Enter Following text

Acquire::http::Proxy "http://proxy_ip:proxy_port";

Acquire::https::Proxy "https://proxy_ip:proxy_port";

```

It survives reboots as the configuration is in a config file saved permanently. Now, let us see how to make other terminal programs use proxy and there are two ways. One is user specific way and would not work for every user and the other one works for all. The Universal way involves changing the **/etc/environment** file by adding the following lines:

```
https_proxy="http://proxy_ip:proxy_port"

ftp_proxy="http://proxy_ip:proxy_port"

http_proxy="http://proxy_ip:proxy_port"

```

Save the file and rejoice!

For the user specific method edit your **.bashrc** and add the following lines.

```
export http_proxy=proxy_ip:proxy_port
export https_proxy=proxy_ip.com:proxy_port

```

Rejoice, almost all cli programs will work using this proxy, those that don't will have an option in their help menu.
