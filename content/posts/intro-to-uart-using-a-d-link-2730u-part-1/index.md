---
title: "Intro to UART using a D-Link 2730U"
date: 2021-06-19
categories: 
  - "hardware-hacking"
  - "mips"
  - "reverse-engineering"
  - "tricks"
  - "troubleshooting"
  - "uart"
tags: 
  - "dlink-dsl-2730u"
  - "linux"
  - "minicom"
  - "re"
  - "terminal"
  - "usb-to-ttl"
cover:
  image: "images/img_20210517_004718-e1624079352531.jpg"
---

**THIS ARTICLE IS FOR INFORMATIVE PURPOSES ONLY AND I WILL NOT BE HELD LIABLE IF YOU ELECTROCUTE YOURSELF WHILE REFERRING TO IT NOR WILL I BE LIABLE IN ANY OTHER WAY FOR ANY LOSS THAT YOU EXPERIENCE FOR ANY REASONS. STAY SAFE, HEADER PINS LOOK SHORT AND CUTE BUT THE PUNCTURES THEY MAKE HURT AS HELL.**

From time to time I get super excited about Hacking into hardware and making it do things it wasn't meant for, I would start a project do some research and then put the project on Hold. If I had completed all these projects I would have been running Linux on a cheap Chinese watch phone watch(I don't know what else to call it.), created some wild IOT based devices but all these projects are currently waiting for attention in some obscure folder on my computer.

![Lit AF pic of DSL-2730U Internals](images/img_20210517_004801.jpg)

Fast forward to May 2021 I found an ADSL Modem + Router in a cabinet at home, It was just sitting there doing nothing so I decided I will dump the firmware, Extract the OS and If possible either reflash it after some modifications or find vulnerabilities and miss configurations. This time I thought to myself I will not put it on hold, fun fact I did put it on hold but after learning a lot(from a noob's perspective). Without wasting anymore words lets get Into it.

**Device Name: D-Link 2730U**

**OpenWRT Support: No**

**OpenWRT Page Link:** [https://openwrt.org/toh/d-link/dsl-2730u](https://openwrt.org/toh/d-link/dsl-2730u)

**WLAN Hardware: Broadcom BCM4313**

**Architecture: MIPS**

**OS: ThreadX or Azure RTOS**

![](images/d-link-dsl-2730u.jpg)

The Version I have is different from the one being talked about on OpenWRT and there fore I had to figure some things on my own. When It comes to connecting to the device for configuration there are plenty of options like Web Interface, Telnet and SSH. The default credentials being **admin/admin**.

But connecting via these common means isn't very exciting, so i started looking for UART pins. Opened the device shell and there were 4 pin headers waiting to be populated. Before we proceed lets learn a bit about UART.

**[Universal Asynchronous Receiver-Transmitter](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)** : UART is one of the simplest communication devices. It is a universally accepted standard for Asynchronous Serial Communication allowing you to interact with a device or a system. Speeds are configurable and the data is transferred as bits one by one. In its most basic form it uses 4 connectors for Ground, Voltage, Transmit and Receive as shown below.

![](images/lpc1768serialconnection-2.jpeg)

The connections between 2 UART devices should be as follows:

1. Voltage Pin Device 1 connected to Voltage Pin Device 2

3. Ground Pin Device 1 connected to Ground Pin Device 2

5. Transmit Pin Device 1 connected to Receive Pin Device 2

7. Receive Pin Device 1 connected to Transmit Pin Device 2

But before we connect with the pins we need some info and some hardware. We can not just connect these 4 pins with USB just because the pin names are similar, that won't work. We need a device to act as an intermediary and for that purpose I chose a cheap USB to TTL device as shown below.

![](images/usb_to_rs232_ttl_converter_module_adapter_board.png)

Now moving on to connection, we need to find out which Pin on the circuit board of the ADSL modem + router is Vcc, Gnd, Tx and Rx respectively. For this I used a cheap multi-meter as shown in the below image.

![](images/digital-multimeter-mastech-mas-830l.jpg)

**Theory and Reasoning behind using a multi-meter:** Out of the 4 Pins we know that the voltage on Vcc and Gnd has to be constant 3.3V and 0V respectively when measured with respect to a Known ground point on the circuit board like a pin already marked Gnd or metal shielding around a circuit component etc. The pin Tx is used to transmit data which is done by varying the voltage levels on that pin. So if we measure the voltage values of the remaining 2 unidentified pins when the device boots up, we should see the voltage levels on one pin(Tx) fluctuating while those on the other(Rx) staying constant, This is because during boot most devices push a lot of data through serial ports via Tx, its mostly informative text but may also be error codes or logs while as no other device is connected Rx stays flat. Armed with this reasoning lets proceed with the procedure:

1. Turn On your Multi-meter and set it to Voltmeter Functions with voltage range being the smallest that contains 3.3V, In my case I could either set it to 2V or 20V, as a reading of 3.3V would not be possible in 2V configuration I chose 20V.

3. Place the probes with black on Gnd pin and the red one on the Pin being tested.

5. Turn on the Modem and notice the voltage readings. If it fluctuates between 0-3.3V it is most probably Tx else Rx.

<figure>

![](images/img_20210619_091336-1.jpg)

<figcaption>

Final UART Pin Layout

</figcaption>

</figure>

Once You have Identified the Pins, simply connect them to the Pins on USB to TTL device as discussed before and connect it to your PC. Next step is to communicate with the device and for that you will need something capable of serial communication. I used minicom because that was the 1st name I saw in a google search. You can also use Arduino's Serial Terminal/Monitor or any other serial communication software.

The connection seemed successful and I was getting data on my screen, mostly stuff related to current tasks the modem was performing sort of like a continuous log as shown below.

But there was an Issue, I could not send data/Input data into the terminal, I almost cursed amazon for delivering a faulty USB to TTL device but found out that the device works just fine and the issue was because of a setting in minicom. The issue was with Hardware Flow control, To resolve this issue:

1. Disconnect your USB To TTL device.

3. Open minicom with -s flag for configuration/setup screen.

5. Go Into Serial Port Setup.

7. Change Hardware Flow Control to No and Software Flow Control to Yes

9. Save Settings and done.

My problems didn't end here but this article does, We'll talk more about the device and what capabilities I had after serial access in a followup article where I will discuss how I dumped parts of the firmware, what I think the memory structure is in this device and we'll hopefully see something mods or vulnerabilities. Until then Stay safe, Mask On and Hack the Planet!
