---
title: "Automating IoC Gathering and Processing with Intel-MQ"
date: 2021-07-22
categories: 
  - "threat-intelligence-collection"
tags: 
  - "bash"
  - "cyber-security"
  - "exploit"
  - "free"
  - "hacking"
  - "information-security"
  - "intelmq"
  - "intelmq-manager"
  - "linux"
  - "open-source"
  - "postgresql"
  - "python"
  - "risk"
  - "terminal"
  - "threat"
  - "threat-actor"
  - "threat-intelligence"
  - "troubleshooting"
  - "vulnerability"
cover:
  image: "images/what-is-growth-hacking.png"
---

Before We start with Intel-MQ let us first understand a few basic terminologies used in the Cyber Security Industry. This is just to give you a refresher and much more detailed content on these terms can be found easily via simple google search.

In Infosec Industry you'll hear the words Threat, Vulnerability, Exploit, Risk, Threat Actor etc a lot but what do they mean? What's the difference between these all? Lets answer these and a lot of other questions. First the Dry and boring definitions:

1. **Threat:** _"In computer Security, a **threat** is a potential negative action or event facilitated by a vulnerability that results in an unwanted impact to a computer system or application."_ A threat can be intentional or accidental. The important point is that a Threat is an Event/Action and has the capacity to disrupt normal operations. Threats can range from an earthquake that destroys the data center to a nation state that gains unlawful access into it.

3. **Risk:** _**"Risk** is the potential for loss, damage or destruction of assets or data caused by a cyber threat."_ It basically represents the likelihood of a threat materializing and how bad can the impact be of such an event/action. So while threat answers the question "What bad thing can happen?" risk answers the question "How serious will the impact be of such an event?".

5. **Threat Actor:** An entity that aims to or has succeeded in materializing a threat against a computer system. Threat Actors can range from a script kiddie to a nation state.

7. **Vulnerability:** A weakness in a software/hardware that can be used by a Threat actor to make a system do things it wasn't meant to.

9. **Exploit:** An exploit refers to the means used to take advantage of a vulnerability. This is the item/object/information that enables a threat actor to actually take advantage of a vulnerability.

Let us look at it from a different perspective, a less "cyber" one. Imagine you are crazy rich and you buy this house in the country side, Its secluded, looks beautiful and sadly has a boundary wall that is just 3 Foot tall, there is no security solution installed. Nearest town is a low to middle income town and it is going through an economic slump.

![](images/lonely-house.jpg)

Let us list the Risk, Threats, Vulnerabilities, Exploits and Threat Actors possible in this case (Not All).

**Risks:**

1. Loss of Money

3. Loss of Life

5. Loss of Freedom

7. Loss of Privacy

**Threats:**

1. Burglary

3. Murder

5. Kidnapping

7. Spying

**Threat Actors:**

1. Professional Thieves who had an eye on you for long time.

3. A random 3 letter Government agency because you tried to expose their over reach.

5. Some Local who is under a huge debt and sees this as the easiest way to become debt free.

7. Some non professional local group of thieves.

9. Some random local you argued with in the market who is now drunk and hell bent on revenge.

11. A bear or some other capable carnivore.

**Vulnerabilities:**

1. Secluded and far from nearest help.

3. A short boundary wall with no wires or other preventive structures.

5. No security System.

7. Owner does not own a defensive weapon.

**Exploits:**

1. Basic ability to be stealth, just enough to prevent the owner from contacting local PD before the threat actor makes the move on him.

3. A ladder or even just some upper body strength to climb the wall.

5. Just basic lock picking or social engineering skills to either break in silently or lure the owner to open the door.

7. A weapon capable of over powering the owner without making a lot of noise, something like a silenced handgun.

These lists are not comprehensive and can include many more items/situations but as an example this is fine. Now to create a situation we can use points from the above list. "**A professional Group of Thieves** planned and executed **a burglary** in the XYZ residence causing a significant **loss off capital** to the owner. The evidence suggests that the thieves **used a ladder to climb** over the **5ft Short boundary wall**, **picked the lock** on the front door and **used chloroform on** the owner while he was sleeping to knock him out." All these words in bold highlight either an Exploit, Vulnerability, Threat Actor, Threat or Risk.

This is how I keep my self from confusing these terms, I hope this helps you too. Given the above situation what do you think the owner could have done to prevent such an incident? Obviously the list is long but before doing anything else the first thing he would need to do is find out what he is up against, If its an area with very low crime rates and civilized population then a higher fence with a basic security system would be more than enough but if he has done something that would make him the prime target of a nation state, he'll need to spend way more money on equipment, setup and personnel. As you can see having an Idea of the possible threats is important when setting up safeguards.

One way to enhance your knowledge of possible threats is by Gathering Threat Intelligence. Back to Cyber world this means collecting information regarding threat actors, the vulnerabilities in your hardware/software systems, exploits available for them, new and existing malware strains. This information will help you determine the level of risk your organization is exposed to in cyber space and will help you determine the least amount of effort and resource required to bring the risk down to acceptable levels. Threat intelligence gathering is vast and no entity can claim to have intelligence about all the threats in the cyberspace but a good action plan can help you achieve more with less input and help strengthen your overall security posture.

A very basic component of TI gathering is collecting, processing and dispersing Indicators of Compromise from TI sources to your internal security team. An IOC is basically information which helps identify Threat actor activity be it malware, phishing attempts etc. The most common IOCs are:

1. Hashes of malicious executable

3. IP addresses of malicious servers

5. Domains and URLs that either host or facilitate malicious operations

7. Email addresses which are known to be source of phishing mails.

9. Specific File names in specific locations.

11. Specific registry keys and values

As Cyber space becomes more and more crucial for organizations and individuals, it attracts more threat actors and this translates to an increased volume of TI. Processing all this TI manually is expensive and time consuming, for this reason there are a number of tools both paid and open source that aim to automate the process. In this article we will talk about Intel-MQ which is a TI aggregation tool, It is free, Open Source, extensible and its development is partially funded by the CEF framework of European Union. It is a multipurpose tool and can have many applications but here we will see how we can use it to gather IoCs from free sources like ThreatFox and then push them into a postgresql database from where they can then be either sent for processing or just stored for internal use.

## Installing Intel-MQ

Although you can find the installation instructions in the documentation [here](https://intelmq.readthedocs.io/en/maintenance/). A few things in my experience were not clear, after having installed it for more than 6-7 times on different systems I think I may have a much more comprehensive guide but even if you follow this guide do go through Intel-MQ's documentation, It is well written and at no point in time I felt like sleeping while reading it.

1. First of all, I tried to set it up on debian many times but had issues so we'll use Ubuntu server.

3. While installing python modules make sure you use sudo consistently just to avoid problems later.

5. Now let us begin by setting up the required repository. For this visit [here](https://software.opensuse.org/download.html?project=home:sebix:intelmq&package=intelmq) and select Ubuntu as your OS, then select "Add Repository and Install Manually".

7. From the text that appears, use the instructions/commands specific to your version of ubuntu. I was using Ubuntu Server 20.04 so I ran the following commands.

```
sudo echo 'deb http://download.opensuse.org/repositories/home:/sebix:/intelmq/xUbuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/home:sebix:intelmq.list
curl -fsSL https://download.opensuse.org/repositories/home:sebix:intelmq/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_sebix_intelmq.gpg > /dev/null
sudo apt update
```

5. This will set up the repository, now we can install prerequisites, intelmq and a web frontend, called intelmq-manager, for managing it with the following commands:

```
sudo apt install python3-pip python3-dev python3-psycopg2
sudo pip3 install beautifulsoup4 OTXv2
sudo apt install intelmq intelmq-manager
```

This completes the installation procedure and will install some packages required only when fetching data from a particular source. In our case, the above installation steps include dependencies required for getting TI from Alienvault OTX and storing it in postgreSQL. Now before we get started, let me give you a tour of the front end and some of its important settings.

## Intel-MQ Manager Frontend Tour

After You have installed intel-MQ, set-up an account and saved your api key as and when the installation guides you to. You need to start redis first and then Intel-MQ, Ideally you would not need to start redis manually as it is installed as a service and is enabled during the installation process meaning it will start automatically but its good to check if everything is as planned. Use the command below to check if redis is working.

```
sudo systemctl status redis
```

![](images/imq1-1.png)

If you see something like this you are good to go otherwise use the following commands to enable redis service and start it.

```
sudo systemctl enable redis
sudo systemctl start redis
```

If you face any issues, know that I believe in you and google is your best friend. Now its time to start intelmq, use the following command:

```
sudo intelmqctl start
```

![](images/imq2.png)

This means the setup was successful and we have no errors for now. You can now go to

```
http://<IP of IntelMQ VM>/intelmq-manager/
```

Once there you will see the following page

<figure>

![](images/3imqmgr-edited.png)

<figcaption>

IntelMQ Manager Login Page

</figcaption>

</figure>

Here Just click on Login and provide your username and password. Once successfully logged in the text above the login button will indicate the username you ave logged in as. We can see five links in the bar containing the Login button. We will look at each of these and get a brief idea of what their role is.

### About

This tab contains introductory information regarding intelMQ and version information regarding IntelMQ as well as IntelMQ Manager. But the most important section on this page is the Debugging section which shows all the paths used by intekmq and also what they are used for along with all the environment variable with their present value.

![](images/4imqmgr.png)

This information is usually useful when debugging issues in IntelMQ and resolve minor issues.

### Check

This tab basically shows the results of internal checks and if anything goes wrong with the core infrastructure/applications used in IntelMQ.

![](images/5imqmgr.png)

### Configuration

This page is where you build the entire flow using various Collectors (Bots that collect data from a specified source), Parsers (Bots that clean the collected data and parse it into a more structured data), Experts (Bots that augment the information contained in collected/parsed data with other related bits of information) and Outputs (Bots used to output the processed and augmented data into files, databases etc). The building process is easy and uses a drag and drop mechanism as you can see below.

![](images/6imqmgr.png)

As you can see a flow is already constructed here. Looking at the color coding red is used for collectors, green for parsers, blue for experts and yellow for output bots. The arrow between them represent the pipelines between these bots and show where a bot gets its input from and to which bot it outputs. Also detailed bot related configurations are possible while dropping a bot from the selection panel, the detailed setting/config windows contains a large number of settings and to find about each and every setting I would recommend going through the documentation. We will take a look at some of these settings while configuring our intelMQ instance for threat intelligence collection.

Once you are done setting up and configuring bots in the draw zone I would recommend you click on Save Configuration button which should be pulsing yellow. Once that is done we can move to the next page.

### Management

This page gives you the ability to either control the entire botnet (all the bots) or each bot independently, enabling you to Start, Stop, Reload or Restart a bot/botnet. After every change in configuration of a bot on the configuration page I restart it so as to load the new config. Clicking on a bot will take you to a different page called Monitor where you can inspect its functioning in a detailed manner.

![](images/7imqmgr.png)

### Monitor

This page contains a list of queues in the current configuration and shows the number of entries in each queue.

![](images/8imqmgr.png)

Clicking on a bot name in the left panel allows us to look at the bot more closely and in detailed manner.

![](images/9imqmgr.png)

This view is much more detailed and provides control over individual bot, allows us to inspect the bot and look at logs. I find the logs extremely useful as they allow you to troubleshoot various types of issues.

## Using IntelMQ to gather IOCs from Threatfox

Before we start with configuration let us look at ThreatFox to find our options and how they translate into configurations. Go to [ThreatFox](https://threatfox.abuse.ch) then click on "Data" and select "Export", you will reach the following page.

![](images/10imqmgr.png)

I feel it is better to fetch "Recent datasets" every 47 hours and 59 Minutes, this is so that we get the least amount of overlap between consecutive data requests. Keeping it less than 48 Hours enables us to not miss even a single IOC. Right click on the "Recent additions" download link and copy the link. Now lets move to IntelMQ configuration page and place the bots as shown below. While placing each bot you will be asked for configuration details just scroll down and click "Ok". We will configure each of these bots separately.

![](images/6imqmgr-1.png)

Once arranged in this manner double click on the collector bot which will show the detailed configuration window as shown below, yours may have empty fields.

![](images/11imqmgr.png)

Refer to the documentation for detailed explanation of these options. We will only change the **http\_url, name, provider, rate\_limit options under the yellow bar with "runtime" in them.**

**http\_url** contains the url you copied from the ThreatFox Export page. The bot will reach this link and download the content there, In our case it'll be a csv file (chosen for their ease of processing).

name and provider help IntelMQ link each and every IOC to its source.

**rate\_limit** tells IntelMQ to go to the specified link again after this many seconds. As we have decided to repeat the process every 47 Hours and 59 minutes, It translates to 172740 seconds.

Once done we can Move to configuring next bot i.e. the csv parser where you will have to tell the parser which columns to classify as what and which columns to ignore.

![](images/12imqmgr.png)

We will only edit columns setting found under "runtime" section. We have set the following list of columns, the naming convention to be followed can be found in the documentation [here](https://intelmq.readthedocs.io/en/maintenance/dev/harmonization-fields.html).

```
["","","extra.ioc_value","classification.identifier","","malware.name","","","","","","","",""]
```

An empty "" means ignore this column. You can choose the fields as per the data you are getting. Once this is done save the configurations and move to next bot i.e. the output bot.

![](images/13imqmgr.png)

Here we change the engine to "pastgresql" and almost all other settings are a result of steps performed using [this](https://intelmq.readthedocs.io/en/maintenance/user/bots.html#sql) as a resource. Do follow the provided resource as it helps you initialize your postgresql server and get it ready for use with IntelMQ.

Save the configuration and restart the bots from Management page (I prefer starting the bot that is last in the chain first and then move backwards). Now you can see the botnet gathering and processing IOCs.

This was just a basic introduction, for more details regarding operating IntelMQ please refer to the documentation it is very insightful and interesting to read as well. Hope this gets you started with TI gathering. Stay healthy and Hack the Planet!

## ###########################################################

## Common Issues and Solutions

This section of the article will remain dynamic and will be updated as and when I come across a new issue.

### Redis Not working

Sometimes it may be the case that redis may not work, use the following command to check what the issue is.

```
sudo systemctl status redis
```

If the above command shows that it is not working and the details mention an issue related to "Failed to start Advanced key-value store.redis-server.service", sudo run the [redsol.sh](https://github.com/geekypanda411/scripts/blob/master/redsol.sh) bash script (Even though I wrote it I would suggest you don't run random bash scripts from internet without looking at what they do).
