---
title: "I see a RAT in that AppX!"
date: 2024-08-03
categories: 
  - "malware-analysis"
tags: 
  - "appx"
  - "malware"
  - "rat"
  - "windows"
cover:
  image: "images/a5de5b4f-81c0-475d-bc1f-43854a355e83-edited.jpeg"
---

![](images/a5de5b4f-81c0-475d-bc1f-43854a355e83-edited.jpeg)

## Indicators

| **Property** | **Value** |
| --- | --- |
| **SHA256 Hash** | 6fa0abac20898d5f0f922ea560b95a13b25f03fb6c5c066d033271dd71aaa66a |
| **NetSupport Connectivity Server IP** | 173.46.80.233 |
| **Open Ports** (As of 03/08/2024) | 22, 443, 3389 |

## Introduction

I came across a sample recently on [MalwareBazaar](https://bazaar.abuse.ch/sample/6fa0abac20898d5f0f922ea560b95a13b25f03fb6c5c066d033271dd71aaa66a/) tagged as a ZIP file. In my mind I thought it'll have an ISO or a .LNK file and some other files in support roles... The usual phishing attachment package.

I had some time at hand during the weekend so I decided to see what it led to. To my surprise, while it was a ZIP file it seemed like a package file (AppX/MSIX). This got me excited since I had not had the opportunity to analyse an AppX file till then. Time to bring out the technicals!

![](images/rocy_tech.webp)

## Going through the Contents

This is a directory listing of contents extracted from the ZIP file. Date of Modification sets this sample to have been packaged on 17th July 2024.

![](images/dir_listing.png)

This reminded me of the android's APK format and its internal structure, the manifest, the signature etc. Since manifest is what I was aware of, that is where I started. However, do make a note of the PowerShell Script with the odd name "asdkfjlgbnaserfgjobnwortg.ps1", we will come back to it.

### AppxManifest.xml

Below are the contents of the manifest file, let us have a look.

![](images/appxmanifest_xml.png)

So the package wants us to believe it is Google Chrome and I am fine with it but then why use "NOTEPAD" as the Application ID, plenty of other chrom-ish words to choose from. All this while its publisher is Huus Consulting Aps??

Looking at the "<Capabilities>" tag values the application requests to run with full trust. Digging a bit through [Microsoft's documentation](https://learn.microsoft.com/en-us/windows/uwp/packaging/app-capability-declarations) we see that this capability level provides the package the ability to carry out Inter Process Communication and play around with the Component Object Model components on the system.

Going back to the contents of the "<Applications>" tag, we see the line 22 referring to the executable "PsfLauncher64.exe", "Windows.FullTrustApplication" as the entry point and "NOTEPAD" as the application ID. On checking the hashes of PsfLauncher64.exe, It turned out to be a Microsoft distributed file and a little bit more digging got me to this github repository of [MSIX-PackageSupportFramework](https://github.com/microsoft/MSIX-PackageSupportFramework) maintained by Microsoft.

### The Psf Mystery

The documentation in the repository is really good and I would recommend you take a look but the jist relevant to us is that this framework helps in applying patches to packaged apps distributed as MSIX and no, this won't help you apply malicious patches into any appx/msix package without getting its installation blocked... There is a long chain of trust verification that prevents untrusted applications from being installed, you can read more about it in [this informative article from SentinelOne](https://www.sentinelone.com/labs/inside-malicious-windows-apps-for-malware-deployment/). It is all based on certificates.

The thing with PsfLauncher64 here is that it allows the installing components inside the package to provide command line arguments to other components, very useful in case you are running scripts. The way it functions here is:

- PsfLauncher64.exe execution triggered.

- PsfLauncher64 checks the application ID it is tagged with in AppxManifest, "NOTEPAD" in this case.

- Then it reads the configuration corresponding to the application ID "NOTEPAD" from config.json file.

- Based on the configuration it carries out next steps.

Let us jump into the configuration.

### config.json

![](images/config_json.png)

As you can see, it is fairly straight forward configuration. You have the "id" as "NOTEPAD" as seen earlier, the executable "PsfRunDll64.exe" which we will talk about in a moment. Script execution method set to "-ExecutionPolicy RemoteSigned" which is odd to see but we will cover it soon and some script starting properties but the main highlight is the script path set to our weirdly named PowerShell script.

Lets see why "PsfRunDLL64.exe" is here, as you can guess this too is a Microsoft provided executable and [there is documentation](https://github.com/Microsoft/MSIX-PackageSupportFramework/blob/master/PsfRunDll/readme.md) on what it does. This has to do with the extra work that needs to be done when an x86 application tries to launch an x64 application or vice-versa, which normally is handled by the detours library. But in the case of an AppX/MSIX installation the executables outside of the package do not have the same context, restrictions and permissions as those inside the package. This issue would prevent the rundll32 in the system from loading and running any DLLs in the package, in our case the "PsfRuntime64.dll". To counter this, "PsfRunDLL64.exe" is used as a minimal replacement for the rundll32 executable, allowing the runtime dll to load and things to function.

With that out of the way let us look at the star of the show "asdkfjlgbnaserfgjobnwortg.ps1".

### asdkfjlgbnaserfgjobnwortg.ps1

![](images/asdkfjlgbnaserfgjobnwortg_ps1.png)

I did not leave any parts of the script out and as you can see, this is not a signed script. This is where another tidbit from the PsfLauncher's documentation (Example 4) comes in handy. As per the docs, PsfLauncher uses a signed PowerShell script as the intermediary in case of script executions. The intermediary script "StartingScriptWrapper.ps1" is displayed below:

![](images/startingscript_ps1.png)

As can be seen, this is simply a wrapper to execute whatever PowerShell script is provided as the argument.

Back to the script named by running across the keyboard, lines 2 & 3 will open a browser and display the webpage for google chrome. This seems to be an attempt at making the user believe that the AppX/MSIX package which pretends to be Google Chrome installer actually did something for them.

Line 5 and the "if" statement on line 7 are interesting, the script tries to check the domain victim system is part of. If it is "WORKGROUP" i.e. a standalone system, the script will do nothing and will eventually exit out. However if it is part of a non "WORKGROUP" domain, it will decompress a password protected 7zip archive and then repeat the decompression procedure two more time on resultant 7zip archives using different passwords until it is left with a folder named "soft". This entire differentiation between the action on domain and non-domain systems indicates that the threat actor is primarily interested only in systems that are part of an active directory environment.

In the end the script executes the "soft.exe" obtained from the 7zip archive. Let us look at the contents of the "soft" folder.

**"soft" Directory**

![](images/soft_dir.png)

Below is a table of hash values for the contents. Running them through virustotal we start seeing the NetSupport mentions everywhere.

| File Name | Hash Value (SHA256) |
| --- | --- |
| AudioCapture.dll | A74612AE5234D1A8F1263545400668097F9EB6A01DFB8037BC61CA9CAE82C5B8 |
| client32.ini | 88FC964A3A397A022AFC2F0DD18F2979738C39AB7FEFD48B1709F14237ED2699 |
| HTCTL32.DLL | EDFE2B923BFB5D1088DE1611401F5C35ECE91581E71503A5631647AC51F7D796 |
| msvcr100.dll | 8793353461826FBD48F25EA8B835BE204B758CE7510DB2AF631B28850355BD18 |
| nskbfltr.inf | D96856CD944A9F1587907CACEF974C0248B7F4210F1689C1E6BCAC5FED289368 |
| NSM.LIC | FDBA04FB98DAB25B2E60D5A0A95996F2CAD7BFF0D1803D884400A3D13ACABCF1 |
| nsm\_vpro.ini | 4BFA4C00414660BA44BDDDE5216A7F28AECCAA9E2D42DF4BBFF66DB57C60522B |
| pcicapi.dll | 9074FD40EA6A0CAA892E6361A6A4E834C2E51E6E98D1FFCDA7A9A537594A6917 |
| PCICHEK.DLL | 313117E723DDA6EA3911FAACD23F4405003FB651C73DE8DEFF10B9EB5B4A058A |
| PCICL32.DLL | 07A191254362664B3993479A277199F7EA5EE723B6C25803914EEDB50250ACF4 |
| remcmdstub.exe | 89027F1449BE9BA1E56DD82D13A947CB3CA319ADFE9782F4874FBDC26DC59D09 |
| soft.exe | B2ADA18BBAF798C8A641DF5B0FF1B48006F6029CCB9C5A529D91673367DE3E35 |
| TCCTL32.DLL | 092C3EC01883D3B4B131985B3971F7E2E523252B75F9C2470E0821505C4A3A83 |

Let us check the configuration file "client32.ini" to get more details.

![](images/client32_config.png)

The very first hex value you see up at the top "0x4b37f748" is the checksum, for any configuration to be accepted by the client the checksum needs to be valid. While the rest of the configuration deals with various client features and settings. The interesting part is the configuration under the "HTTP" header.

We see the gateway value set to "173.46.80.223:443". Gateway in case of NSM is a publicly accessible system which can be used to connect to clients that are not in the same network as the system running the NSM manager. Based on this documentation it needs to be a windows system as the gateway software is only available for windows.

Checking this system on shodan, we get three open ports 22, 443, 3389. The system shows up as "WIN-9Q7DGOLE4A8" and seems to have a user account named "Administrator".

![](images/rdp_page.png)

## In the end...

Signed does not mean safe. Do not get your Appx packages from random places. I will be back with more.
