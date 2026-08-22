---
title: "Hello World Done right, Android App Development!"
date: 2020-11-21
tags: 
  - "android"
---

My last post on [Android App Analysis](https://geekypandatales.wordpress.com/2020/08/09/analysing-android-apps/) (Just the Noob Stuff!) really got me interested in Android app structure and internal design. After a lot of time, today I decided to get my hands dirty. Started with a course but soon got bored and moved to making the app right away. Yes, I am Impatient!

I had this Idea in my mind (nothing new and others have probably done it in a better way), I wanted to create an app which would have a single page and be able to calculate hashes and encode decode base64 for me. I know wonderful and mature apps like hash droid already exist but I still wanted to make on and I did, in less than 3 hours! Pretty great I guess, for someone who never wrote a single line of java before!

So Here I am with a detailed explanation of what the code does and also an advice... Just Do IT! But first about the app, It can calculate SHA-1, SHA-256, SHA-384, SHA-512, MD5. It can encode and decode for Base64 and there is a nice little option which will tell you "Coming Soon!". 

My Future plans with this application include adding support for all that is in the Hash Droid application but only for strings and also adding the ability to encrypt strings with some symmetric key cryptography protocols. Also maybe adding ability to perform URL Encoding and other such stuff and native support for faster hash calculations. 

If you look at the source you'll probably find it inefficient and not very pleasing but my objective is not to become a great android dev just to experience how its done so that next time I reverse an android app I feel a sense of familiarity. Because of this the UI takes a hit and so does UX but whatever.

**The Looks**

\[caption id="attachment\_412" align="aligncenter" width="731"\]![UIshot](images/uishot-e1605969347893.png) Ugly As Hell UI\[/caption\]

So here is the UI of the application (Just the schematic final look Next), pretty simple and functional. A text view at top with the app name, a text field to enter text, a drop down list (Google calls it a Spinner) to select the operation to be performed and a text view at the bottom for results.

\[caption id="attachment\_414" align="aligncenter" width="352"\]![finallookshot](images/finallookshot-e1605970100104.png) Clean, Because well...\[/caption\]

So, now that we know I'm bad at UI/UX design lets move forward and have a look at the code!

**The Code**

Criticism is always welcome! So all of my code is in a single file in the main activity. 

![codeuptooncreateshot](images/codeuptooncreateshot-e1605970402360.png)

This is just the first part of the code, Lets see what it does! At first there are some imports which android studio graciously recommends on its own as you code(or copy paste).  Then the "MainActivity" class which basically is sort of similar to "main" in c but don't quote me on that, you would probably find out that they are not if you look deeper. 

In this calls we have a string array which can not be modified because of the use of keyword "final", this array basically helps populate the spinner and also helps us determine what option was chosen by the user. The "onCreate" class is basically what gets everything running when the activity is started or in this case when the app is opened, in this class the second line tells android which layout item to use from resources, then we create a spinner object, set its listener as the same class,create an array object and load entries from string array "options". 

![encodedecodeshot](images/encodedecodeshot-e1605971365297.png)

"b64encode" as the name suggests encodes the input string into base 64 using inbuilt libraries. For this it gets a base64 encoder and passes to it the input string in form of bytes, the output is then returned. For "b64decode" we decode the ascii text to hex byte values and pass it to a decoder we got from the "Base64" class. It results in a byte output which is converted to string and then returned. It's in a try catch block because better safe than sorry.

![hashot](images/hashot-e1605971648825.png)

Now this part of the code was taken from Kospol and it takes care of all the hashing related functionality. Taking a clear text string and an algorithm as the input, returning the hash as the output. We start by creating a MessageDigest object which we update with bytes from our input string and then hash it following which we convert the byte array into a hex string for later conversion to a normal text string. I am thankful to the folks at [Kospol](https://www.kospol.gr/204/create-md5-hashes-in-android/) for this do check their site.

![ifelseshot](images/ifelseshot-e1605972637657.png)

Starting with some initialisation for the text view box and for getting data from the input text box we then use a lot of If else to redirect the process flow towards the respective functions with respective parameters. It's really really simple and maybe even crappy but it works and that is all I care about. There are ifs inside an if just to make sure we only return results if they are actually valid for our use case, unnecessary but still there.

This is all I did in under 3 hours I had a working app which I am using on my secondary device. Watch out for more updates to the code on [github](https://github.com/geekypanda411/PandaCryptUtils).
