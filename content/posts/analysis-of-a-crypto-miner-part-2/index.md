---
title: "Analysis of a Crypto Miner Part 2"
date: 2021-02-20
categories: 
  - "assembly-x86-32bit"
  - "malware"
  - "malware-analysis"
tags: 
  - "ghidra"
  - "ida-pro"
  - "pe-executable"
  - "x64dbg"
---

Welcome, You can check out the [previous article](https://geekypandatales.wordpress.com/2021/02/14/analysis-of-a-crypto-miner-part-1/) If you haven't already, for more context! If you are like me and would avoid JavaScript at all cost, this article will be better than the previous one. Here we will look at How I found the binary that dropped the .vbe script to its location and created the Registry Keys for startup.

There Were in Total 3 **.exe** binaries as shown below. I have a few folders that I exclude in Defender for stuff that may be malware but still too useful and because of this I **did not execute Step 1 -Disable Defender.exe,** also I had 7Zip installed so no need for wrar therefore **did not execute wrar.exe**. Thus I had a very clear Idea that unless it is some binary in the game itself or something that was placed by the Installer, It **had to be Step 3 - Setup\_Install\_Game.exe**

<figure>

![](images/1gameinstallbinaries.png)

<figcaption>

List of Files In Installation Zip

</figcaption>

</figure>

Next, I loaded the file into Ghidra and checked for imports and found that it imports a lot of dll's. I have had no experience with system programming and Syscalls but I know that to get stuff done you need them. So I was on the lookout for Windows SysCalls that would help the program with file and registry Creation/Modification. Luckily if the malware does not employ API Hashing and other advanced techniques, Ghidra can just show you all the dlls and the syscalls a binary imports and uses. Below is an Important Subset of those.

<figure>

![](images/importeddlllist.png)

<figcaption>

Imported DLLs and A DRV

</figcaption>

</figure>

The Most interesting of these are KERNEL32.DLL, SHELL32.DLL and ADVAPI32.DLL. I was not expecting WINSPOOL.DRV It deals with printer related stuff and therefore really suspecious here, but I ignored it as I had other things at hand. Out of these The file creation Syscalls were in KERNEL32.DLL and Registry related Syscalls in ADVAPI32.DLL as can be seen below.

<figure>

![](images/importedsyscallsfromdlladvapi32shell32winspool.png)

<figcaption>

Syscalls Used from above Shown DLLs

</figcaption>

</figure>

Ignoring WINSPOOL.DRV, Following appeared interesting [ShellExecuteW](https://docs.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellexecutew) & [RegCreateKeyExW](https://docs.microsoft.com/en-us/windows/win32/api/winreg/nf-winreg-regcreatekeyexw). Below is the list of Syscalls used from KERNEL32.DLL and [CreateFileW](https://docs.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew) seemed usefull.

<figure>

![](images/importedsyscallsfromkernel32dll.png)

<figcaption>

KERNEL32.DLL Imports

</figcaption>

</figure>

Armed with Information from Microsoft's docs and some basic googling I was sure that if the binary is creating a file, It will use them. I started with static analysis in ghidra, trying to get the file name string and script content but I know from past experiences that All static and No dynamic analysis makes the analysis take too long.

So, I started my Windows 10 Test VM, copied the binary onto it, started [procmon](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) with filters for seeing only registry/file creation/modification events(along with some unnecessary filters to reduce the number of events displayed), The List is below:

<figure>

![](images/procmonfilterlist.png)

<figcaption>

ProcMon Filter List

</figcaption>

</figure>

Next, I started x32dbg, loaded the executable. Then Searched for Intermodular calls as shown below and filtered the ones with useful syscalls one by one, using the filter bar at bottom. Set a breakpoint on all its occurrences(Not very graceful but it gets the job done).

<figure>

![](images/searchintermodcalls.png)

<figcaption>

Searching For Intermodular Calls

</figcaption>

</figure>

Then, I ran the program and Although there were some cases where the code was doing something else. Below we can see the code for creation of the Directory for housing the VBE.

<figure>

![](images/2windowsupdatefilescreatedirectorycodepoint.png)

<figcaption>

Creates Directory using CreateDirectoryW

</figcaption>

</figure>

After this I found out that the malware did not drop a **.vbe** directly, rather it created a **.vbs** file, populated it and then encoded it using another **.vbs** file it drops and deletes after operation completion.

<figure>

![](images/3vbsscriptfilecreatedcodesection.png)

<figcaption>

Malicious VB Script file Created

</figcaption>

</figure>

<figure>

![](images/4encodevbsscriptusedbythem.png)

<figcaption>

VBS to VBE Encoder Script

</figcaption>

</figure>

<figure>

![](images/5malfileinlocation-1.png)

<figcaption>

Encoder Script is Deleted after use

</figcaption>

</figure>

Also, Similarly I was able to find the code block that deals with registry key creation but unfortunately screenshots of that part got deleted but the procedure remains the same only your filter query will change.

With the analysis of the source of the VBE Complete, I will probably look into the JS file in future but No promises. Also below you can see the VirusTotal Report on the Binary as well as VBE script. The binary is known to almost all AVs but the Script is not and that is why Microsoft Defender did Not flag it as malicious.

<figure>

![](images/9zbinary1vtassesment.png)

<figcaption>

VirusTotal Report regarding The Binary Executable

</figcaption>

</figure>

<figure>

![](images/vbescriptdetection.png)

<figcaption>

VirusTotal Report Regarding The VBE Script

</figcaption>

</figure>

Below is the List of **IOCs (Indicators of compromise)** that I extracted from these two files and their operations. Hope It helps you. Keep Hacking!

> **1st Binary Executable**  
> **Hash MD5:** _ae3432722a8acdcdde36f26afc079903_  
> **Hash SHA256:** _a45a358e6f4baf873d6d31b6620b30f956bf31fb5e242c8a47fa09ce35f18883_  
> **Folder It Creates:**  
> _C:\\Users\\<User Name>\\AppData\\Roaming\\Windows Updates Files_  
> **Files It Creates:**  
> _C:\\Users\\<User Name>\\AppData\\Roaming\\Windows Updates Files\\Windows Updates Service.vbe  
> C:\\Users\\<User Name>\\AppData\\Roaming\\Windows Updates Files\\Windows Updates Service.vbs  
> C:\\Users\\<User Name>\\AppData\\Roaming\\Windows Updates Files\\encode.vbs_  
> **Registry Key it adds**  
> _Computer\\HKEY\_CURRENT\_USER\\Software\\Microsoft\\Windows\\CurrentVersion\\Run\\Windows Updates Service_  
> **DLLs It Loads**  
> _KERNEL32.DLL  
> USER32.DLL  
> GDI32.DLL  
> WINSPOOL.DRV  
> ADVAPI32.DLL  
> SHELL32.DLL  
> SHLWAPI.DLL  
> OLE32.DLL  
> OLEAUT32.DLL  
> OLEACC.DLL_
> 
> **2nd Stage Script**  
> **Hash MD5:** b8b2376607b9adc8fa4b9a3bfd5f13d0  
> **Hash SHA256:** 902e55206cd11d42ba4cd820f16fb2aa93fd62e18c66b5cfe8bc81b2bba0f43c  
> **Domains It Connects To:**  
> _http://www.google.com.805186112721761.windows-display-service.com  
> http://www.9654346540506211.best-system-tools.com/_  
> **Programs It Runs**:  
> _chrome/Firefox in headless mode with remote debugging to http://www.google.com.805186112721761.windows-display-service.com_
