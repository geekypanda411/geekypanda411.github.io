---
title: "Malicious Document Analysis: Shredding Docs for Insights"
date: 2023-04-07
categories: 
  - "maldoc-analysis"
tags: 
  - "agent-tesla"
  - "cve-2017-11882"
  - "hacking"
  - "maldoc"
  - "malware"
  - "malware-analysis"
  - "malware-bazaar"
  - "microsoft-word"
  - "rtf"
cover:
  image: "images/article_banner.png"
---

While I have been analyzing malicious documents for some time, I never wrote anything about it and that changes today! We are going to analyze a document I downloaded from [MalwareBazaar](https://bazaar.abuse.ch/) (Lots of love to them!). It turned out to be an interesting experience involving rtf, ole, shellcode etc. I hope this write-up is useful for you as well. Also as always, all feedback is welcome.

## Sample Information

**Name:**a578c79ee5c97c543e2465e9740d3d827e61bddddbd9807a18a79c269e6cb37c.doc

**MD5 Hash:** b6be1d349682bfc62dbf86e68ab8ec4a

**SHA256:**a578c79ee5c97c543e2465e9740d3d827e61bddddbd9807a18a79c269e6cb37c

**File Type:** Office Word Document, Archive Type

**Link:**[Malware Bazaar](https://bazaar.abuse.ch/sample/a578c79ee5c97c543e2465e9740d3d827e61bddddbd9807a18a79c269e6cb37c/)

**Tag:** Agent Tesla

## Analysis

Since the file is a archive type Office Word document, we can just go ahead and extract its contents using 7zip with its "Extract to" option. This is what we saw:

![](images/1_maindoc_extract.png)

Simultaneously I also checked if the file had any macros but there were none, also some interesting information in the document properties:

![](images/1.5_maindoc_wordprops.png)

Based on what I found online, the company name set as "Grizli777" basically points towards the creator's office application suite being pirated, that was expected.

Going through various directories and the XML files in them, I came across something interesting in word\_rels\\webSettings.xml.rels as shown below:

![](images/2_maindoc_wordrelswebsetting.png)

Here the target field was set to\[defanged\]: http\[://\]00000000000OOOOOLLLLLLLL000000000000LLLLLLLOOOOO00000000000LLLLLLLOOOOO0000000000LLLLL00000000000OOOLLLLLLL@3221468051/x……xx…….doc

There were multiple things to look into in this target value.

- First, this reminded me of the "Capturing NTLM Hashes using frameset" and if you do visit this your browser will tell you that you are signing into the site. I did not go into this aspect.

- Second the number 3221468051 was initially confusing but then I remembered the Decimal form of IP addresses, basically you can write an IPv4 address in the decimal format and it would still be valid. On converting it translated to "192.3.179.147".

- Then I visited the link "http\[://\]192.3.179.147/x……xx…….doc" to see if the download works without the @ and part before it. It worked!

Now I had a new file to analyze. Based on the output of file command "x……xx…….doc" was in RTF format.

![](images/3_seconddoc_filetype.png)

Interesting, it was time to use rtfdump to see its components.

![](images/4_seconddoc_rtfdumpview.png)

The 4th one seemed interesting, it had the magic value of a doc file. Extracted it with below command:

```
rtfdump.py -s 4 -H -E -d x......xx.......doc > extDocFileFromRTF
```

Running file command on "extDocFileFromRTF" I saw the expected file type.

![](images/5_thirddoc_filetype.png)

Next up was checking for OLE Objects in this file using oledump as shown below.

![](images/6_thirddoc_oledumpviewstream.png)

Only 1 stream? Displaying its contents.

![](images/7_thirddoc_oledumpvewcontentstream.png)

At first it seemed like something random but after extracting it with below command.

```
oledump.py -s 1 -d extDocFileFromRTF > oleObjectFrmDocFile 
```

I took the file to virus total and the result left me happy as well as curious.

![](images/8_fourthfile_vtcheck.png)

Happy because it did point out what it could be, curious because why was only Tencent able to identify it as an exploit for CVE-2017-11882?

Before we move forward let us talk about CVE-2017-11882. It is a remote code execution vulnerability in Microsoft Office products because of improper handling of Objects in memory. Affected versions include MS Office 2007 SP3, MS Office 2010 SP2, MS Office 2013 SP1 and MS Office 2016. You can check this [link](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2017-11882) for more details.

Back to the analysis, The contents of file "oleObjectFrmDocFile" were not in PE format which was expected so it was time for some shell code analysis. I went ahead with the GUI version of scdbg with below settings.

![](images/9_fourthfile_scdbg.png)

Running this gave a lot of interesting output:

![](images/10_fourthfile_scdbgoutput.png)

From scdbg's output we had the URL for next stage which turned out to be a .NET binary with some obfuscation applied to class and other names but de4dot was able to convert them into something readable. While the analysis of that particular file is pending I will however add its hashes here.

**Name:** vbc.exe

**Type:** .NET Binary

**MD5:** 1d2e530be1bc9a98c41429524a89c79e

**SHA256:** fb79bf743f1d8ec783dffc9e68d31bbe19d8f26954bea74ba81b7842ae36a820

**Dropped To Path:** C:\\Users\\Public\\vbc.exe

End of line for this write-up, however I will be back with more. Until then, stay safe and enjoy!

## IOCs

### HASHES(SHA256)

a578c79ee5c97c543e2465e9740d3d827e61bddddbd9807a18a79c269e6cb37c

9371815faf7cd46af659a6f59a79dace44ffbaee521216f42088f822bd46428e

fb79bf743f1d8ec783dffc9e68d31bbe19d8f26954bea74ba81b7842ae36a820

### URLs(Defanged)

http\[://\]00000000000OOOOOLLLLLLLL000000000000LLLLLLLOOOOO00000000000LLLLLLLOOOOO0000000000LLLLL00000000000OOOLLLLLLL@3221468051/x……xx…….doc

http\[://\]192.3.179.147/55/vbc.exe
