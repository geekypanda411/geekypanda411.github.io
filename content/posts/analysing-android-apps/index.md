---
title: "Analysing Android Apps"
date: 2020-08-09
categories: 
  - "android-app-reversing"
tags: 
  - "aes"
  - "aescrypt"
  - "android"
  - "apk"
  - "apktool"
  - "cbc"
  - "engineering"
  - "gui"
  - "iv"
  - "jadx"
  - "linux"
  - "reverse"
cover:
  image: "images/jadxgui_com_mainactivity_decrypt_go_to_def.png"
---

So recently I started looking at android application reversing because I wanted to reverse engineer the method which a suspicious looking proprietary application uses to update notification etc. on my sort of smart, watch. But in the middle of that project I got side tracked by another application my friend brought to my notice. The application name won't be disclosed as I still have to hear a reply from them regarding the issues I found also the name(referred to as target from this point onward) is really not important to understand what went wrong.

**Background:** My friend messaged me a screenshot where the target claimed their app did not require any special permissions, my friend wanted to know if it was safe to use because the app belonged to a company with not a very good image. I was intrigued and wanted to find out what was inside and how it worked but without installing the app anywhere so basically conducting static analysis.

**Setup:** Here I mention the setup I used, we will eventually install more apps/modules but this is enough to start:

1. Debian VM as the Base OS (4GB RAM, 2 Cores, Internet Access)
2. Installed apktool and jadx-gui for analysis.
3. [This](https://github.com/geekypanda411/Android_Reverse_Engineering_Automation_Scripts/blob/master/android_rev_engineering_auto_setup.py) automation script for easier processing.

**Process:** Before we continue we need to procure the apk which was simple enough.

1. Run the python script with proper parameters. This script basically runs apktool -d on the apk and creates a folder to save jadx related files after which it parses the AndroidManifest.xml for app components that are exported or have MAIN intent action and Launcher Category (i.e. the activity that starts when we open the app). ![](images/autoandrev_b4_run.png)
2. Looking at the output from the script we see three exported activities and two with MAIN intent action and LAUNCHER category as shown below.![](images/autoandrev_result_exportscan-1.png)![](images/autoandrev_result_maindefaultscan1-1.png)![](images/autoandrev_result_maindefaultscan2-1.png)
3. All the exported activities are permission protected so it does not pose much issue. Looking at the components with MAIN and CATEGORY I feel It'll be a good place to start when we start with code analysis. But first we need to manually check the AndroidManifest.xm for interesting things like permissions which the script does not show(for now). I have compiled everything that I found interesting as shown below.![](images/androidmanifest_perms.png)
4. Clearly, the application can determine when the device completed the boot process, it can download content without showing notification which when viewed in context to what this app does (sort of like a video sharing and video repository stuff) seems to be ok but looking at the credibility of the provider I personally would not feel comfortable with it, It can Install and remove packages but obviously it will need your permission for the same still interesting, then a permission related to google cloud to device messaging and an unknown permission the one with DBREAD.
5. Also, the app has a fallback mechanism and may operate on HTTP if HTTPS is unsuccessful which I believe can put the user's credentials and some personally identifiable information in risk as the app has a login functionality.
6. The application lacks any native libraries and has lots of analytics stuff built into it, which can be a privacy issue but we won't go there because almost all applications have some inherent privacy risk associated with them.
7. Now is the time to load the target apk in jadx-gui as shown below by running command jadx-gui abc.apk from terminal.![](images/jadxgui_after_run_default_page.png)
8. Now we head to the com.xyz.common.activities.MainActivity as it had the MAIN and LAUNCHER tags. This is how it looks:![](images/jadxgui_com_mainactivity_expand.png)
9. It seems overwhelming at first but as you brush through the code you see its not. You don't need to be great at java to understand this, I can't write hello world in java to be honest but I can read it and get an idea of what its doing and for all the situations where I can't, we have google to help us. I won't explain the code you see here or this article may not materialize ever. Now we will start diving into parts of code to understand what is happening. ![](images/jadxgui_com_mainactivity_netw_logging.png)
10. There is a lot to see in the above pic but some important points are that the app appears to be logging (using C0817H.MyLog) user's telecom providers mcc and mnc which are enough to identify the country and the telecom provider. Also the C0817H.chkStatus seems to be interesting we will take a look at both. ![](images/jadxgui_com_utils_vpn_network_check.png)
11. As can be seen the app also logs the connection type and tries to ascertain if the user uses a VPN, all of this is then logged using MyLog (present in com.xyz.common.utils.C0817H) which we will look at now. ![](images/jadxgui_com_utils_mylog-1.png)
12. Looks like the dev was french as chaine is french for chain and vide french for empty. But the interesting bit is that the app is using android's default logging mechanism for sending logs, details [here](https://developer.android.com/reference/android/util/Log#i\(java.lang.String,%20java.lang.String\)). As we can see logging depends on z2 also which gets its value from the comparison which checks for the first string str for being null, if null the logging process does not proceed. Now lets get back to MainActivity where reading through code for some time my eyes light up. I see decrypt in the code and immediately I ask "What are they hiding?". Take a look at what I found and see me going to the part of app's decompiled code where decrypt has been declared. ![](images/jadxgui_com_mainactivity_decrypt_go_to_def.png)
13. Clearly the code above is trying to decrypt string resource named "defurl" (probably meaning default url) using decrypt method of C0817H. Looking at the method below I was shocked. See I'm not a java expert and definitely not a cryptography expert but I think its easy to tell that one of the two string inputs a decrypt method takes must be the password(usually) so at this point I had an idea that the dev maybe using fixed password for encryption and decryption. ![](images/jadxgui_com_utils_decrypt_encrypt_fixedpassword.png)
14. Next was to see how the crypto works here which was easy as all I had to do was go to declaration of AESCrypt.decrypt and what I saw was not good. Although on the first look it appeared to be using AES in CBC mode with PKCS7 Padding (google will help if you don't know how it works) but with a deeper look I found the scottyab.aescrypt.AESCrypt on github and it hasn't been updated in about 6 years(readme was updated 3 years ago). Not only this but the dev also used a blank IV (Initialization Vector) which makes the AES-CBC vulnerable and may leak parts of the key used. Also, the key derivation process used here is not very secure and simply uses the SHA-256 hash of the provided password. Looking at all this I was sure I would be able to decrypt whatever has been encrypted using this function, but the question was what needs to be decrypted. ![](images/jadxgui_com_scotty_nulliv_aes_mode_settings.png)
15. As this method was used to decrypt a string with name "defurl" so there could be other such strings. I checked once again where the decrypt method in utils.C0817H was being used and I narrowed down some strings with names "str1" "str2" "str3" "str4" "str5" "file" "url". Such strings and there values can be usually found in apktool\_abc/res/values/strings.xml where you can find them with these names.
16. I created a small python script for decryption and gave these as input along with the password that we found in the code as plain text. ![](images/python_aes_crypt_implementationj-1.png)
17. This script to my surprise ran without errors in the first go (which happens rarely) and gave the following output which contains ip addresses and urls to that companies assets and there fore have been redacted. ![](images/python_aes_crypt_result_endpoints_file.png)
18. Now i knew what each of these was. "url" was the url that the company was using to serve content on mobile apps, abc-domain.list was a file probably containing a list of domains which looking at some related code seemed like a way to change the domain used in case the previous one stops working, str1-5 were ip's to servers from which the file abc-domain.list was retrieved as shown below. ![](images/jadxgui_com_utils_getdomainlist.png)
19. Now to the url, I tried visiting it but it gave me internal server error which felt odd so I looked at code once again and found this piece of code in MainActivity. ![](images/jadxgui_com_mainactivity_setting_authorized_user_agent.png)
20. This code basically sets a custom user agent string for the webview component being used in this app. This string at the end would turn out to be something like "Mozilla/5.0(Linux;Android 5.1.1;OPPO A33 Build/LMY47V;wv) AppleWebKit/537.36(KHTML,link Gecko) Version/4.0 Chrome/43.0.2357.121 Mobile Safari/537.36 abcAndroidApp/0.55" if you don't spend time finding the version as even then you can use 0.55 it's hard coded probably for times when the application for some reason is not able to get the version.
21. I used a firefox extension edited the user agent string and tried the url and it worked. So they were basically checking the user agent string to make sure the visitor is from the app. I was able to view all the content on this url as a mobile app user would.

**Impact:** Lets talk about impact, well it isn't something that would give me a shell but this certainly helps an attacker, this exposes the companies assets to the attacker who can then route his efforts towards these and these may be easier to pwn compared to well known public facing assets thus easier to penetrate.

That's all for today, I'll probably get back to the bluetooth watch app. Have a Nice Day and Keep Hacking!
