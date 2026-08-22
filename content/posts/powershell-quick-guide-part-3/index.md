---
title: "PowerShell Quick Guide Part 3"
date: 2020-07-12
categories: 
  - "powershell"
tags: 
  - "bash"
  - "error"
  - "geek"
  - "hacking"
  - "modules"
  - "python"
  - "system"
  - "terminal"
  - "troubleshooting"
  - "windows"
---

Welcome back, Now we will look at some conditionals, loops and more.

* * *

**If-elseif-else:** A very well known conditional, lets look at how it is written in powershell.

_**if(condition1)**_

_**{**_
_**action1**_

_**}**_
_**elseif(condition2)**_
_**{**_
_**action2**_

_**}**_
_**else**_

_**{**_
_**action3**_

_**}**_
You can also use Regex and regex operators in conditions.
* * *

**for loop:** A well known loop and its implementation in powershell.

_**for($i = initial\_value; condition; Increment/decrement)**_

_**{**_
_**action**_

_**}**_
In case you want multiple variables to control your for loop.
_**for( ($i = 0), ($j = 0) ; ($i+$j) -lt 10 ; $i++, $j++ )**_
_**{**_
_**action**_

_**}**_

* * *

**while loop:** This loop first checks condition and then executes the action, it needs a counter or some method to prevent it from running forever.

_**while(condition)**_

_**{**_

_**action**_

_**}**_

* * *

**do-while loop:** This loop first executes the action and then checks the condition and continues to do so as long as the condition is true.

_**do**_

_**{**_

_**action**_

_**}while(condition)**_

* * *

**do-until loop:** This loop first executes the action and then checks the condition, it continues to do so as long as the condition is FALSE. When condition becomes true it stops.

_**do**_

_**{**_

_**action**_

_**}until(condition)**_

* * *

**foreach loop:** This loop iterates over each and every element/object present in the specified variable similar to _**for i in some\_list**_ in python.

_**foreach($var in $variable\_with\_lots\_of\_objects)**_

_**{**_

_**action**_

_**}**_

Important Info: ForEach loads all elements into the memory and then acts on them one by one, this approach is fast but memory expensive.  An alternative is ForEach-Object which relies on some kind of streaming mechanism e.g. pipe etc to provide it with elements one by one, this is memory efficient but takes a performance hit.

* * *

Switch Statement: This statement will help you control the flow of your script based on user input or other variables.

_**switch($controling\_variable)**_

_**{**_

_**condition1 {action1}**_

_**condition2 {action2}**_

_**condition3 {action3}**_

_**}**_

This is a very basic introduction to switch, it can do much more and i suggest you check powershell's documentation on switch [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_switch?view=powershell-7).

* * *

**write-host:** The "print" of PowerShell.

_**write-host "Text To Print"**_

* * *

**Read-Host:** The "input()" of PowerShell.

_**read-host 'Enter Whatever You Like!'**_

* * *

**where-object:** A really useful cmdlet which provides search/filtering capabilities.

_**cmdlet | where-object {condition}**_

for example, showing files with extension '.exe'

_**get-childitem "C:\\Users" -recursive | where-object {$\_.extension -eq ".exe"}**_

Here, get-childitem shows all the items in the given path (similar to ls in bash),  recursive performs the same action on all the folders in the specified path, this output is piped to where-object. $\_ tells it to check one item at a time on each output row and look for item whose extension is equal to ".exe"

There are a number of other possible criterion you can use for filtering.

* * *

Functions: Now we look at how to define a function and some really cool things powershell does for us.

_**function fxn\_name(\[data\_type\_optional\]$variable1,$variable2)**_

_**{**_

_**action**_

_**}**_

This is the most basic form of a function, but let us assume you created a script with a function in it, how can you execute it? The first option is to run the script and have the function called in the script as shown below.

_**fxn\_name(value\_for\_variable1,value\_for\_variable2)**_

Simple, but what to do if you want to import this function into your powershell session and only run it when you wish and not need the script to be executed every time. Then you will need to source your function which can be done as follows.

_**. .\\script\_with\_fxn\_of\_interest.ps1**_

this loads the function into powershell and makes it available for execution anytime during that session.

Another cool thing powershell does for you is taking care of inputs to function. After you source a function you don't have to call in the way mentioned above you can do something shown below.

_**fxn\_name -variable1 value -variable2 value**_

Thus powershell allows the input to be provided in a way similar to properly implemented command line arguments without any extra code in the script.

* * *

This is all we have for now but this isn't all there is in powershell, to go into more detail check out the documentation for powershell, it is really insightful and to be honest "Not Boring at All". Happy Hacking!
