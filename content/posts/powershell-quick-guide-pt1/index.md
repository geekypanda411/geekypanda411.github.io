---
title: "Powershell Quick Guide Part 1"
date: 2020-07-11
categories: 
  - "powershell"
  - "tricks"
tags: 
  - "bash"
  - "geek"
  - "linux"
  - "system"
  - "terminal"
  - "troubleshooting"
  - "windows"
---

So, I've been busy learning some stuff and eventually it'll all make its way to this blog but I guess it will take some time. On the bright side, here is some of the most important stuff I think you should know(and I should remember) about powershell! I won't list out every cmdlet(command), you have Powershell ISE for that, this post is just to introduce you to the way powershell scripting is done.

Before we begin, let me tell you that "PowerShell is Awesome!" It's Open Source(Sort of!), makes windows automation extremely easy, has seen a lot of development and it's python like ease make it an enjoyable language for scripting also powershell is case-insensitive and thank god because otherwise I would have faced a 1000 capitalisation errors in every script. It is based on .NET and is object oriented where everything is an object, has attributes and methods. It is part of Windows Management Framework and Common Engineering Criteria.

* * *

**cmdlet**: A cmdlet pronounced as commandlet is powershell version of a command because Microsoft likes to name things differently. all commandlets have abase structure as shown:

_**verb-noun**_

Where verbs like get, set, start, stop etc are commonly used along with others. These are combined with nouns representing the object you want to perform action on e.g service, process etc.

* * *

**get-help:** it resembles man from the linux land and will help you get help pages for whatever cmdlet you supply as an argument:

**_get-help commandlet\_name -ShowWindow_**

**_\-ShowWindow_** shows the same help content but in a GUI window.

_**\-detailed**_ in place of -ShowWindow shows you a detailed help page in CLI

* * *

**get-command:** Helps you get a list of all available commands in your current powershell session. You can use it with various filters, which makes finding commands easy.

_**get-command \*service**_

Shows all the cmdlets with "service" at their end.

* * *

**get-executionpolicy:** Tells you what execution policy your system is following. Execution policy basically determines which powershell scripts are allowed to execute. Following are different Execution Policies:

1. Restricted: No Scripts
2. All Signed: Only digitally Signed local Scripts by trusted publisher.
3. Remote Signed: Remote scripts signed by a trusted publisher.
4. Unrestricted: All Scripts

for development related purposes you may have to change the execution policy to Unrestricted, this is how you can do it:

_**set-executionpolicy unrestricted**_ 

CAUTION: Keeping execution policy Unrestricted and running scripts that you don't understand is an easy way of getting your windows installation into trouble. **DON'T DRINK AND SET-EXECUTIONPOLICY.**

* * *

**Pipe:** If you have had experience with command line on linux, this pipe is similar to that pipe. All it does is forward output of a cmdlet to the other as input and just like in linux it is represented as "|".

* * *

**Formatting:** Although there are a million formatting options possible the following few will be some of the most used.

_**cmdlet | format-table -wrap**_

shows the output in form of a table.

\-wrap is for enabling word wrap.

_**cmdlet | format-list -wrap**_

shows the output in form of a list.

Almost all output you see in powershell goes through some form of formatting by default so as to trim it down and make it more readable.

* * *

**cmdlet.get-type():** Using "_**.get-type()**_" you can determine the type of object a commandlet outputs which can then be useful in debugging, conversion and formatting etc.

* * *

**Aliases:** Just like bash, powershell also has aliases, some declared by default while others you can declare yourself:

_**get-alias**_

shows a list of all currently set aliases

_**new-alias -name 'alias\_name' -value 'commandlet/action'**_

Creates a new alias with given name and value.

* * *

**Variables:** Powershell handles variables in a way similar to python where you don't have to explicitly state the data type of a variable but you can if you want to. Below is how we declare a variable in powershell:

_**$variable\_name = value**_

_**\[data\_type\]$variable\_name = value**_

Declaring variable with a data type:

_**clear-variable -name variable\_name**_

clears the value of variable to NULL.

_**remove-variable -name variable\_name**_

deletes the variable

_**${variable-name} = value**_

Variable names with special characters in them need to be enclosed in { } as above.

_**get-variable**_

shows you all the variables in the current session including environment variables.

_**$Error**_

This variable contains all the errors you have encountered on powershell in the current session.

* * *

That's All for This part, you'll see more powershell in upcoming posts, stay tuned and keep Hacking!
