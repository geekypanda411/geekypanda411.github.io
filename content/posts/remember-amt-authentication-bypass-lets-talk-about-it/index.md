---
title: "Remember AMT Authentication Bypass? Let's Talk About it..."
date: 2019-09-09
categories: 
  - "old-vulnerabilities"
tags: 
  - "2017"
  - "5689"
  - "active-management-technology"
  - "amt"
  - "burpsuite"
  - "cve"
  - "cve-2017-5689"
  - "geek"
  - "hacking"
  - "intel"
  - "intel-amt"
  - "intel-me"
  - "kali"
  - "linux"
  - "privacy"
  - "privesc"
  - "privilege-escalation"
  - "proxy"
  - "silent-bob-is-silent"
  - "vulnerability"
cover:
  image: "images/kc-turn-amt-off-700x812.png"
---

So back in 2017 a really dumb but high impact Vulnerability was found in Intel's Active Management Technology (AMT), Intel® Standard Manageability (ISM) or Intel® Small Business Technology (SBT) given a CVE-2017-5689. It allowed an unauthorized personal to take over a system remotely without the need for an actual username or password. The vulnerability was trivial to exploit and Microsoft reported the use of same in a data stealing malware.

For those who don't know, AMT or Active Management Technology is a remote administration technology for system administrators, it runs on a separate microprocessor called Intel Management Engine. It is a hardware based management tool which does not depend on the OS running on the system to be managed. Due to it's independence from OS and low level nature it is an extremely powerful interface capable of diagnostics, repair, update, monitor and maintain a supported system.

In my personal testing, I had successfully rebooted a test system, changed its public IP and thus rendered it unusable. These acts would surely alert the Blue teams in an organisation but there were several other options which could allow an attacker to install persistent malware in the firmware of affected systems. Intel was quick to issue a fix but as per my observation it took about 5-6 months for affected organisations to get completely patched.

**Let us talk about what went down?**

The reason behind this vulnerability was a single line of code and to be specific a wrongly used variable name.

```
strncmp(computed_response, user_response, response_length)
```

This line compares the User Response (Hash generated on login) to the one already stored, the third parameter is the number of characters to compare. Now this last parameter should have the value equal to number of characters in the response already present on the system. But in the actual code this variable had a value equal to the number of characters in the response provided by the user. So If the response provided by the user were only 5 characters long for some reason then this statement would only compare the first five characters of computed\_response to user\_response. You can see the problem now. But the actual problem is that when the last parameter is zero then this statement always returns TRUE. So if you can edit the response so as to send back 0 character string you'll be logged in.

On Learning about it I was shocked, thought it can't be this simple because editing a response is a child's play now a days with burp and other Request-Response Tampering tools. I though there must be a catch. I fired up shodan and searched "port:16992,16993 intel" and as expected there were a myriad of systems with AMT port exposed. But not all were exposed so I had to look for the versions between AMT Version 6.x and 11.6.  Surprisingly that too was a long list.

**Let us look at Exploitation.**

As I mentioned before exploiting it was easy.

1. Fire up Burp.
2. Visit the ip:port address of the target system.
3. Configure burp proxy in your browser, turn it on.
4. You'll be prompted for a username and password for the target system.
5. I usually use "admin" for both, habits.
6. Press ok and intercept it in burp.
7. Edit the response part to look like this response=""
8. Then forward and boom you are in.
9. You'll have to repeat this process multiple times when engaging with the target server so keep an eye on the responses.

Here are a few screenshots showing some parts of the accessible AMT interface.

\[caption id="attachment\_167" align="alignnone" width="1364"\]![AMTHKDISC2](images/amthkdisc2-1.jpg) The Login Prompt\[/caption\]

\[caption id="attachment\_163" align="alignnone" width="1349"\]![AMTHKINSYS1](images/amthkinsys1.jpg) After Bypass Overview Page\[/caption\]

\[caption id="attachment\_164" align="alignnone" width="1349"\]![AMTHKINSYS2](images/amthkinsys2-1.jpg) Power Menu\[/caption\]

\[caption id="attachment\_165" align="alignnone" width="1346"\]![AMTHKINSYS3](images/amthkinsys3-1.jpg) Power Policies\[/caption\]

\[caption id="attachment\_166" align="alignnone" width="1348"\]![AMTHKINSYS4](images/amthkinsys4-1.jpg) Network Options\[/caption\]

After the first search I started keeping continuous tabs on the list of vulnerable systems in the time of 5 months(approx) all most all of the systems were updated to a newer and patched version.
