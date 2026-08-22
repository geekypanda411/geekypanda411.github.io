---
title: "X86-32Bit Assembly Basics Part 2: Brief Introduction to Number Systems, Endianness, Computing Architecture Types &amp; Data Types"
date: 2020-04-05
categories: 
  - "assembly-x86-32bit"
tags: 
  - "assembly"
  - "assembly-x86"
  - "geek"
  - "hacking"
  - "intel"
  - "kernel"
  - "linux"
  - "system"
  - "windows"
cover:
  image: "images/shutterstock_386_processor_intel.jpg"
---

Today, we will look into some of the basic things we need before we can dive into X86-32Bit Assembly.

# Position Systems

A Position system is basically a way of representing a value, the value won't change but the representation may e.g. we know 2 means two as in two counts of something but you should also know that in a different position system (Binary) 10 means two same as 2 in decimal or 2 in hexadecimal. So what is all this confusion and fuss?

The thing is we humans are completely fine with decimal system(or atleast some of us are) but not machines, machines today are digital and talk by using either a 0 or a 1 and that is why binary exists. As for hexadecimal and octal, they exist so as to bridge the gap between binary and decimal for humans to make working with it easier. We will ignore octal for now but if you are curios just read the introduction section of octal on Wikipedia [here](https://en.wikipedia.org/wiki/Octal).

## [Decimal Numbers](https://en.wikipedia.org/wiki/Decimal)

Lets begin with what we already know Decimal system. Its a base 10 system which means it has 10 unique symbols for number representation (0 to 9 called digits). These are combined together to represent different numbers. Any number having more than one digit has higher place value digits to the reader's left and lower place value digits to the reader's right.

```
135 * 10 = 1350
3100 = 100 + ((10^3)*3) or ((base^place value of included digit)*the digit itself)

```

 

## [Binary Numbers](https://en.wikipedia.org/wiki/Binary_number)

A binary number has only two symbols (Base 2) which it uses in different combinations to represent other numbers. These symbols are set to 0 and 1. The reason why machines only work on binary is because our present digital machines have only two differentiated states ON and OFF, using a combination of various On and OFF's your system empowers you to play GTA Vice City as Tommy Vercetti. This means that the system has to take input from the user in the language they understand, convert it to language it understands, process the binary data and then convert it again for output in a language the user would understand.

In binary every symbol represents a two raised to the power equivalent to the place value of the symbol, then multiplied with the value of the symbol. Each Binary digit is called a bit and represents a single On or Off. In most dis-assemblers a binary number is represented by appending a b at the end.

## [Hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)

Hexadecimal number system is interesting to say the least and acts as a bridge between binary and decimal due to its easy convertibility. Hexadecimal has a Base of 16 and because of that it uses symbols 0 to 9 and A to F. Together these are used to represent data. Hexadecimal numbers are usually written in the following manner to avoid confusion with decimal 0xAF, 0x54 etc.

Being base-16 hexadecimal system can represent numbers from 0-15 where 15 is represented by 0x0F. Because of this if you were to convert it into binary you would need 4 bits or a nibble to represent it correctly. In most dis-assemblers a hexadecimal number is represented by appending a h at the end.

## Significance

Before we move forward lets talk about the significance of all this here with an example. You run a program that asks your age in integer form. You enter your age, the program stores it in binary in its memory, the CPU uses operations on it to get the desired output. If you were to understand how the CPU got your age from memory and what operations it did you'll need to know hexadecimal as all operation codes or opcodes are in hexadecimal along with all memory addresses. So to actually be able to look beneath the abstraction layers, created to make life easy, you need to know these systems and how to convert one form into the other.

## One's Complement

This is a procedure on a binary number where you flip all the bits ie all zeros become one and vice-versa.

e.g. one's complement of 0010010 is 1101101.

## Two's Complement

This is another procedure on binary numbers where first all the bits are flipped ie finding its one's compliment and then a binary 1 is added to it. The resulting number is said to be the two's complement of the number we started from.

e.g. Two's Complement of above bit sequence would be 1101110

In computing it is used to represent negative numbers as a machine inherently has no concept of negative positive it just knows 0 or 1.

# [Endianness](https://en.wikipedia.org/wiki/Endianness)

Endianness basically tells how the ends are aligned ie what each end (left and right) of a sequence of digits represents. It is something that I believe could have been avoided altogether and yes there may be advantages of not going the traditional way but for someone who has to read assembly and look at hex memory dumps, it just is a PIA. Enough rant, there are two main types of endianness Big and Little.

1. Big Endian: Suppose a hexadecimal Number 0x004A56FF (32Bit) if it were to be stored in Big-Endian format, it will be stored in a way that its Least significant bytes (right side) are stored on higher memory addresses and Most Significant bytes on Lower memory addresses and to be honest it does sound a bit off but if you were to read a memory dump from such a system you would see this stored as 004A56FF which is the actual number so easy to read for humans.
2. Little Endian: Now assume the same Number is to be stored in Little endian format, it will be stored in such a way that its Least significant bytes will be on lower memory address and Most Significant Bytes will be on Higher Memory address which sounds right but when you see a hex dump of the memory you will see it as FF564A00 which is difficult to read but you'll have to adjust because Intel x86 uses Little Endian for storing data in its memory (RAM) and Big endian when storing it in registers.

Conversion from Big to Little Endian is easy just reverse the entire number and then again reverse every byte of it independently. This is just for you the system does not does it this way.

# Architecture Types

Although computer architectures can be divided into many types, one of the most fundamental classification is on the basis of its [instruction set](https://en.wikipedia.org/wiki/Instruction_set_architecture). These are the two main types.

1. [CISC or Complex Instruction Set Computing](https://en.wikipedia.org/wiki/Complex_instruction_set_computer): In this type of approach a single instruction executes multiple low level operations consuming more resource cycles. These have variable length instructions and comparatively less number of registers. Obviously the instruction set is big and a bit bloated but it provides performance advantages as usually complex tasks that would take a combination of multiple instructions can be done with a single instruction. The architecture' that use it include x86, AMD64, IA64 etc
2. [RISC or Reduced Instruction Set Computing](https://en.wikipedia.org/wiki/Reduced_instruction_set_computer): In such an approach each instruction does little work and takes less number of cpu and data cycles such that all other tasks can be achieved by using a combination of these. These mostly have fixed size instructions and have large number of registers. This approach is best suited for efficiency and some architectures based on it are ARM, PowerPC etc.

# Data Types A Comparison

Data Types here basically refer to how much memory is allotted to a pre defined type of data e.g. char, int etc.

Name of Data Type In C       Name of Data Type in X86(Intel)    Size

Char                                          byte                                                      8 Bits

int/short                                   word                                                     16Bits

int/long                                     Double Word                                      32Bits

Double/Long Long                  Quad Word                                         64Bits

Long Double                            Double Quad Word                           128Bits

The naming and sizes are a little bit different for Linux as it uses AT&T convention.

# 0x00

That's It for this part, In the next part we will talk about the X86-32Bit architecture Itself and Register Types.
