---
title: "The PM KID problem!"
date: 2018-08-17
cover:
  image: "images/handshake.gif"
---

Not long time ago we came across KRACK Vulnerability found in the implementation of WPA-2 protocol suite, I was excited and amazed but for me it didn't prove to be very useful as I lack the expertise as well as the Time to target someone and test this Vulnerability.

But as we say "Hackers break security and not hearts!" and here we are with yet another article talking about a new way to Hack a specific type of WI-FI Access Point and this time it's a lot more rewarding.

This new attack is pretty amazing and innovative, In this case we \[the attacker\] do not need the AP to have already authenticated clients which makes it usable in almost all situations not only this but it also makes results trust able because  absence of clients means no probability of getting a wrong password in EAPOL Handshakes. Also we need not to worry about Losing EAPOL frames because of the distance between AP and us. On top of all this the data it gives out is in simple hex and not in special formats. All these advantages make it my favorite WPA2 targeting attack but this attack has it's own set of disadvantages. This vulnerability Basically works by performing an offline brute force attack on the PMKID where

        **PMKID = HMAC-SHA1-128(PMK, "PMK Name" | MAC\_AP | MAC\_STA)**

HMAC-SHA1-128 is how we represent the use of SHA1-128 bit for message authentication.

PMK is the WIFI Key or Password you are after.

"PMK Name" is a fixed string.

MAC\_AP is MAC ID of Access Point

MAC\_STA is the MAC ID of your machine.

This makes PMKID a wonderful attack vector but the mitigation of this attack is extremely easy. Just by using a Dynamic PMKID and not using PMK in it, the way it's done in WPA2 ENTERPRISE makes this attack useless. Which brings us to the disadvantage part. This attack does not work on WPA2 ENTERPRISE and even on WPA2 PERSONAL its success depends on whether the AP supports roaming mode or not, which now a days is commonly set On but can be easily turned off from within the WiFi AP management interface. This means that this attack has a smaller target base and its mitigation is extremely easy should the manufacturers chose to mitigate it.

But that's enough of the negativity, we have a rough Idea about what we are dealing with and what we need to do. Basically we have to

1. Initiate connection with an AP and capture its 1st message when EAPOL 4-way Handshake begins.
2. extract PMKID from that message.
3. use brute-force or dictionary attack against the acquired hash and BOOM!!

Let us begin! For this you need a few extra tools and you'll have to make and make install them from their source-:

- [hcxdumptool v4.2.0 or higher](https://github.com/ZerBea/hcxdumptool)
- [hcxtools v4.2.0 or higher](https://github.com/ZerBea/hcxtools)
- [hashcat v4.2.0 or higher](https://github.com/hashcat/hashcat)

Hashcat yields best results when you have opencl components installed on your rig/setup, otherwise it impacts the performance ( hash rate) severely. Bad news installation of opencl and related packages on Kali is a really difficult task and a long one too. You can run hashcat without them but the performance won't be good.

Also you need a WIFI Card capable of Monitor mode, I use TP-LINK TL-WN722N v1. Here are the steps-:

**_hcxdumptool -o outputfile.pcapng -i wlan1mon --filtermode=2 --filterlist=filter.txt --enable\_status=1_**

This step uses a tool named hcxdumptool to get the required 1st message of complete 4 way handshake, stop it when it says something like PMKID found, it may take some time (10-20min). The -o option simply is for setting output file name, -i for wifi interface running in monitor mode, --filtermode=2 specifies the use of filter mode 2 in which the tool only targets MAC ID's specified in the --filterlist= option. --enable\_status=1 shows status messages on terminal where 1 is for showing EAPOL related messages.

Making that filter.txt is easy, make an empty text file and add the target MAC ID in it, save it and done.

_**hcxpcaptool -z my.16800 outfile.pcapng**_

This one gets the usefull PMKID from the output file (pcap format to hex) of hcxdumptool so as to present it gracefully to hashcat. -z option tells the output file name. Also takes input pcap file as an argument.

Things became a little buggy after this. So my OS didn't have the required hashcat (Probably too beta for Kali!) so i downloaded the binaries and ran it from there but it gave out a weird error, this new version of hashcat simply didn't pick up the file "my.16800" so I had to supply the hash manually in the command as an argument. You will have to replace "actual\_hash" with your own hash that you copy from the output file of hcxpcaptool.

_**./hashcat64.bin -m 16800 actual\_hash -a 3 -w 3 --force**_

This instructs hashcat to use mode 16800 which basically relates to hash type being worked on in this case using -m 16800 argument. -a 3 is for specifying attack mode, in this case 3, which is brute-force. -w 3 refers to work load profile which decides how demanding will hashcat be, 3 is for High and you can go upto 4 but it might lead to unresponsiveness. --force is for avoiding warnings.

This is How i used it, but a better way would be to use custom built specific word lists and rules for speeding the process. For using a wordlist use -a 0 and name of wordlist at the end, you will find an example of that in the help page of hashcat.

Thank you for reading all the way, If you want to have a look at my KRACK article then [click here.](https://geekypandatales.wordpress.com/2018/02/05/k-r-a-c-k-vulnerability/) Stay Happy and Keep Hacking!
