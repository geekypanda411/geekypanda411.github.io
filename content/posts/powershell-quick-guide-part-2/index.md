---
title: "PowerShell Quick Guide Part 2"
date: 2020-07-12
categories: 
  - "powershell"
  - "tricks"
  - "troubleshooting"
tags: 
  - "geek"
  - "python"
  - "system"
  - "terminal"
  - "windows"
---

Continuing our Journey, in this part we will dive deeper into the world of cmdlets.

* * *

**Arrays:** Powershell too, like most other programming languages has some data structures and one of them is an array. An array is an indexed collection of items and in case of powershell these items need not be of the same data type.

_**$array\_name = @(element1,element2,element3...)**_

Creating an array.

Creating a Multi-Dimensional array.

_**$mltdarray = @(element0ofarray0, elemente1ofarray0),@(element0ofarray1,element1ofarray1)**_

_**$array\_name\[index\]**_

_**$mltdarray\[arrayindex\]\[elementindex\]**_

For accessing element at specified index.

_**$array\_name\[index\] = value**_

For replacing an element at specified index with given value.

By default, arrays in powershell are of fixed size and you can not change their size after declaration but we can proceed via other routes for the same.

_**$array\_name.IsFixedSize**_

Checks if the object on which it is supposed to act is of fixed size, in case of arrays it

_**\[System.Collections.ArrayList\]$ArrayList = $array\_to\_be\_edited**_

_**$ArrayList.Add(element)**_

_**$ArrayList.Remove(element)**_

This creates an array list(sort of like python list in regards with the ability to change size), which you can then edit using the above specified ways. Another alternative is:

_**$array\_name += element**_

This adds element to the end of the array

* * *

**Hash Tables:** Sort of like a python Dictionary, stores data using 'key' 'value' pairs. Here is how we can declare and initiate a hash table.

_**$hashtable = @{key1 = value1; key2 = value2; key3 = value3}**_

This general implementation does not care about order as in any scenario accessing a value  using a key would not depend on the order, but if you need it to be ordered for printing or other reasons you can create an ordered hash table as below:

_**$hashtable = \[ordered\]@{key1 = value1; key2 = value2; key3 = value3}**_

To Show all the keys or values in a hash table.

_**$hashtable.keys**_

_**$hashtable.values**_

To show a value linked to a particular key.

_**$hashtable\['key'\]**_

To replace the value of a particular key.

_**$hashtable\['key'\] = value**_

To add a key value pair to the hash table.

_**$hashtable.Add('key',value)**_

or

_**$hashtable = $hashtable + @{key = value}**_

To remove a key value pair.

_**$hashtable.Remove("key")**_

* * *

**Operators:** We won't go too deep into this as you probably know most of these.

+,-,\*,/,% etc Mathematical Operators

\-eq, -ne(Not Equal), -lt, -gt, -le(less than or equal), -ge, -contains, -not contains etc. Comparision Operators.

\-like, -notlike, -match, -notmatch, -replace etc. Regex Operators.

\-and, -or, -xor, -not, -band, -bor, -bxor, -bnot etc Logical Operators.

\=, +=, -=, \*=, /=, %= etc. Assignment Operators.

There is an entire post on operators in powershell documentation linked [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators?view=powershell-7).

Just like .split('delimiter') in python we have the following in powershell.

_**$string\_variable -split 'delimiter'**_

Another interesting method powershell provides is -join which may seem to work in a mysterious ways but is actually simple. Lets look at an example:

_**$some\_array = @("hello", "how", "are", "you?")**_

_**$some\_array -join 'Betty'**_

gives the following output:

_**helloBettyhowBettyareBettyyou**_

As you can see, it joins the elements using the provided string as the filler, also there is no "Betty" at the end because there is nothing to join "you" to.

That's it for this one, we will have more of powershell soon! Happy Hacking!
