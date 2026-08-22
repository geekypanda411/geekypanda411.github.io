---
title: "X86-32Bit Assembly Basics Part 4:  Addressing modes, Stack Frames &amp; More"
date: 2024-06-10
categories: 
  - "assembly-x86-32bit"
  - "malware-analysis"
tags: 
  - "assembly"
  - "c"
  - "programming"
  - "windows"
  - "x86"
cover:
  image: "images/image-1-edited.png"
---

In the previous part we looked at Common registers in x86, Stack and related instructions. Now we will look at Addressing modes, segmentation, some more basic instructions, calling conventions, "Call" & "Ret" instructions and their impact on the stack.

## x86 Addressing Modes

Addressing modes determine how data is addressed or taken into account with the instruction at hand. This can be carried in multiple ways as mentioned below:

<figure>

| Mode | Description | Examples |
| --- | --- | --- |
| Immediate | Data is provided explicitly with the instruction itself i.e. no use of registers or memory to provide data. | mov EAX, 64h; #Moves 0x64 into EAX. |
| Register | Data is placed in a register and then that register is referred in the instruction to address the data. | mov EAX, EBX; #Moves the contents of EBX register into EAX register. |
| Memory | Here, data is placed in some arbitrary memory location and then the memory address is referenced to make use of that data. It can be done in multiple ways using a combination of registers, explicit address values and offsets. | mov EAX, \[EBX\]   #Here \[EBX\] means the data stored at the address mentioned in EBX.   mov EAX, \[0x7fffffff\]   #Moves data present at 0x7fffffff to EAX. |

<figcaption>

X86 Addressing Modes

</figcaption>

</figure>

**NOTE: Due to architectural and design complexities x86 does not allow direct explicit memory to memory data transfers. Therefore an instruction like "mov \[0x7ff4f6f8\], \[0x7fffffff\]" would be invalid. It has to be register to memory or vice versa. We will discuss a few instructions where this does not seem to be the case, but all in due time.**

## Segmentation

Segmentation was a way to provide logically contiguous, bounds checked memory regions for specific type of data. This feature, however, ended up being ignored due to other features like paging and at present x64 based systems do not use segmentation at all, even windows in 32 bit does not use it, Instead it follows a flat memory model supported by paging and virtual memory.

So then why are we looking at it? Well, some disassemblers may still show you addresses like DS:\[0x4f\] or you may see windows referring to FS:\[0x30\], so for better understanding we will have to go through these:

<figure>

| Name | Descriptor | Intended Use |
| --- | --- | --- |
| Code Segment | CS | Store Executable code |
| Data Segment | DS | Store Data |
| Stack Segment | SS | Store Stack Information |
| Extended Segment | ES | As desired by developer |
| General Purpose | FS | As desired by developer |
| General Purpose | GS | As desired by developer |

<figcaption>

x86 Segments

</figcaption>

</figure>

Based on this info DS:\[0x4f\] would refer to the address:

<Base Address of the Data Segment> + <Offset 0x4f>

As these are no longer used in the protected mode (mode where memory addresses are virtual) windows chose to use FS (on x86) & GS (on x64) to refer to the Thread Environment Block (TEB) which contains information about the currently running thread and also a reference to Process Environment Block (PEB) which contains information related to the process it is part of. We will talk about these structures in a different series. You can check out [this](https://rvsec0n.wordpress.com/2019/09/13/routines-utilizing-tebs-and-pebs/) amazing article for more detail.

## Some Basic Instructions

Please refer to the article for instructions:

[X86-32Bit Assembly Basics Part 4a: Some Important Instructions](https://geekypandatales.wordpress.com/2024/06/01/x86-32bit-assembly-basics-part-4a-some-important-instructions/)

## Simplifying Things

But let us stop for a minute and simplify things. Let us try to correlate the assembly concepts with those of modern languages like c, c++ or rust.

It is easy to correlate the logical and arithmetic concepts since those remain the same. While we do not see explicit "mov" equivalents a lot in modern languages and you may want to thank your compiler for that.

Now onto the most important part, functions. In modern languages functions provide various advantages like code reuse, code segmentation etc. All that is possible in assembly as well with the help of subroutines. One important aspect of functions in modern languages is that generally a function can not access the local variables etc. of its caller unless explicitly specified and this helps in preventing unwanted modification to the memory contents of the calling code, providing a separation between the two. Something like this (but not as rigid) can also be done in assembly using separate stack regions to each subroutine called stack frames. This ensures that the subroutine does not tamper with the memory contents of the caller unless it explicitly wants to.

## Stack Frames

A stack frame is the region between the base of the stack \[EBP\] and the top of the stack \[ESP\]. You can consider it as a subroutine's own little stack which it can use freely without harming the calling code's memory contents.

A stack frame only exists for the duration of existence of the subroutine, when the subroutine returns its stack frame ceases to exist.

## But what about maintenance tasks?

We have gone through some instructions, created a parallel between the modern day languages and assembly but one thing we still have not looked at is how is all this glued together? As in, a calling function may have some data in its registers and the function called may want to use those so who does the maintenance tasks like saving those registers and how do we pass on arguments and who cleans the stack once a sub routine is about to return? The answer is your assembly code will have to, assembly does not provide creature comforts like a garbage collector etc.

But then is there a general convention on how it should be done? Because if you leave it entirely on people, each will have their own way of handling these things....

Thankfully, we as humans agreed on multiple sets of rules/guidelines to streamline and standardize things like how parameters should be passed to a subroutine, how data in registers should be handled and by whom etc. Each of these sets is called a calling convention.

## Calling Conventions

Calling conventions are a set of guidelines that provide clarity on the following points:

- The order in which parameters are allocated and passed onto a called subroutine.

- Which registers the called subroutine needs to preserve for the caller.

- How stack maintenance tasks are to be divided among the caller and called subroutines.

These decisions influence the performance of the system and therefore we now have multiple different accepted calling conventions used in different architectures, operating systems and use case scenarios.

**Note:** As per Intel's ABI (Application Binary Interface) preserving EAX, ECX & EDX are the caller's responsibility whereas the preservation of the other registers is the responsibility of the called subroutine. All the calling conventions we will look at below conform to this.

Since there are so many, we will only go through four of the most used ones:

### **cdecl or C declaration**

It is the default calling convention for C compilers on x86, but, some compilers may allow or use a different one. Below is a list of its guidelines:

- Arguments to the subroutine are passed from right to left through the stack i.e. the first argument will be closest to the stack top.

e.g. For a subroutine named someFunc and needing arguments arg1, arg2, arg3 in that order. arg1 will be closest to ESP then arg2 and then arg3.

- The code calling a subroutine is responsible for cleaning the stack after subroutine returns. **This allows for an interesting possibility: Variadic Functions (Functions which can accept variable number of arguments every time they are called).**

- Return values are provided through EAX register.

### stdcall

It is the standard calling convention for Microsoft Win32 API (which you will see being used a lot in windows malware). It closely resembles cdecl but with a major difference.

- Arguments to the subroutine are passed from right to left through the stack i.e. the first argument will be closest to the stack top.

- Unlike cdecl, here the subroutine called is responsible for cleaning the stack before returning.

- Return values are provided in EAX.

### Microsoft fastcall

Other compilers like gcc etc. also offer fastcall calling convention but compatibility between all those is not guaranteed.

- First two arguments that would fit are passed using ECX & EDX respectively, the rest are passed using stack from right to left.

- The subroutine called is responsible for cleaning the stack before returning.

- Return values are provided in EAX.

### thiscall

Used for calling C++ Non-Static member functions. This one has two different variants depending on the compiler.

**For GCC:** thiscall resembles cdecl with a minor difference.

- Caller cleans the stack.

- Parameters are passed from right to left using the stack.

- A "this" pointer (pointer to the object of the class of which the member function is being called) is added to the stack last as if it were the first parameter.

**For Visual Studio:** thiscall has two sub-variants depending on whether it is a variadic function or not. But the common guidelines in both cases are:

- "this" pointer is passed in ECX.

- Parameters are passed from right to left using the stack (except for the "this" pointer).

- For variadic functions in thiscall, the caller cleans the stack whereas for non-variadic functions the callee cleans the stack.

## A Practical Example

Let us look at the below code to understand the stack frame concept a little more clearly. What better way than to start with hello world? Consider the C code below:

```
#include <stdio.h>

int main()
{
    int userChoice = 0;
    printf("Hello World! This is the C Runtime Example!\n");
    scanf_s("%d", &userChoice);
    printf("Your choice: %d",userChoice);
    return;
}
```

When compiled with Visual Studio 2022 in X86 Release Configuration, it gives this block of assembly (provided below!). To be honest, this is not all of it... there is a lot of other assembly that is not directly related to our C code and so we will ignore it for now. But we will come to it later on. The objective for now is to understand the instructions that we see below and their impact on stack.

```
.text:00401090 ; int __cdecl main(int argc, const char **argv, const char **envp)
.text:00401090 _main           proc near               ; CODE XREF: __scrt_common_main_seh+F5↓p
.text:00401090
.text:00401090 userChoice      = dword ptr -8
.text:00401090 var_4           = dword ptr -4
.text:00401090 argc            = dword ptr  8
.text:00401090 argv            = dword ptr  0Ch
.text:00401090 envp            = dword ptr  10h
.text:00401090
.text:00401090                 push    ebp
.text:00401091                 mov     ebp, esp
.text:00401093                 sub     esp, 8
.text:00401096                 mov     eax, ___security_cookie
.text:0040109B                 xor     eax, ebp
.text:0040109D                 mov     [ebp+var_4], eax
.text:004010A0                 push    offset _Format  ; "Hello World! This is the C Runtime Exam"...
.text:004010A5                 mov     [ebp+userChoice], 0
.text:004010AC                 call    _printf
.text:004010B1                 lea     eax, [ebp+userChoice]
.text:004010B4                 push    eax
.text:004010B5                 push    offset aD       ; "%d"
.text:004010BA                 call    _scanf_s
.text:004010BF                 push    [ebp+userChoice]
.text:004010C2                 push    offset aYourChoiceD ; "Your choice: %d"
.text:004010C7                 call    _printf
.text:004010CC                 mov     ecx, [ebp+var_4]
.text:004010CF                 add     esp, 14h
.text:004010D2                 xor     ecx, ebp        ; StackCookie
.text:004010D4                 xor     eax, eax
.text:004010D6                 call    @__security_check_cookie@4 ; __security_check_cookie(x)
.text:004010DB                 mov     esp, ebp
.text:004010DD                 pop     ebp
.text:004010DE                 retn
.text:004010DE _main           endp
```

If this feels crazy, remember this is less than 20% of what was in the binary... but you don't have to worry a lot. Once we Go through a few commonalities the above assembly block will look more approachable.

Just in case you are wondering, this is the text view of IDA after loading an executable in it. Also, since the source code was our own, I loaded the pdb (debug symbol file) of the executable as well... That is the reason you are able to see same variable names in IDA & VS2022.

### Function Signature

The very first line, given below, is not even assembly x7D. This is the function signature.

```
.text:00401090 ; int __cdecl main(int argc, const char **argv, const char **envp)
```

Let us break it down for ease:

**".text"** : Tells the section this code is present in.

**"00401090"** : Tells the address of the instruction if it was loaded at its desired image base.

**"int \_\_cdecl"** : The return value data type of main function and the calling convention it follows, in this case cdecl.

The last part with main and arguments is the default and here the main function is passed three things:

- Number of arguments.

- An array of arguments.

- An array of environment variables set in user's environment.

### The XREFs

The second line also is not assembly. This one has the cross reference to this assembly bock. Basically all occurrences where this code block was called by some other code... those would be mentioned here.

```
.text:00401090 _main           proc near               ; CODE XREF: __scrt_common_main_seh+F5↓p
```

From the above you can interpret that a function/sub-routine called **\_\_scrt\_common\_main\_seh** called this **\_main** function. The exact call instruction used to call **\_main** is at an offset of **0xF5** from the starting address of the above mentioned function.

### Variables & Arguments

Once again, the set of lines below are informative lines added by the disassembler and not actual assembly.

```
.text:00401090 userChoice      = dword ptr -8
.text:00401090 var_4           = dword ptr -4
.text:00401090 argc            = dword ptr  8
.text:00401090 argv            = dword ptr  0Ch
.text:00401090 envp            = dword ptr  10h
.text:00401090
```

This set of lines, lists the parameters and local variables that the function will use and mentions their position on stack with respect to the stack base of this function's stack frame.

**Parameters:** The parameters you see here are by default provided to main function. As the function is following cdecl calling convention therefore the arguments/parameters will be provided on the stack and in such a way that the first argument is the closest to the function's stack base. Since all this is done before the call to this function, the arguments will be outside of the function stack frame. As these are referenced using the stack base, the entries outside of this stack frame (and in valid part of the stack) will be at an address larger than the base of the stack frame of this function, this is because the stack grows in the direction of lower address. Therefore argc, argv, envp have a positive relative address 8h, 0Ch, 10h respectively which basically in terms of absolute address would be (EBP + 8h), (EBP + 0Ch) and (EBP + 10h).

**Local Variables:** As these are declared and used during the function execution, therefore these will be inside the stack frame of this function and have a negative relative address compared to the stack frame base pointer.

The image below should help in visualization.

![](images/image-1-edited.png)

Old EIP was placed there by the CALL instruction and the old EBP was placed by the initial instructions in the current function.

### Prologue

These instructions at the beginning of the subroutine prepare the stack and registers for use by the subroutine, so tasks like stack frame setup, stack space allocation etc. are performed by these:

```
.text:00401090                 push    ebp
.text:00401091                 mov     ebp, esp
.text:00401093                 sub     esp, 8
```

The first one, preserves old EBP onto the stack. **Please note that as of now the data sent to the stack is being saved in the stack frame of the calling function as the new stack frame has not been created yet.**

Second instruction creates a stack frame of size zero (as both stack base and stack top are at the same address).

The third one creates space in the stack frame by subtracting from stack top address.

All this can be achieved by a single instruction "ENTER", however due to performance issues compilers rarely use it.

### Stack Overflow Protections

Below instructions help in identifying cases of stack corruptions and modification of return address (Unauthorized return address modifications can be used to execute arbitrary regions leading to compromise).

```
.text:00401096                 mov     eax, ___security_cookie
.text:0040109B                 xor     eax, ebp
.text:0040109D                 mov     [ebp+var_4], eax
```

\_\_\_security\_cookie is a constant that is executed at the start of the executable, even before the main function. All the code related to stack overrun protection is added by the compiler.

**The idea:** XORing the constant \_\_\_security\_cookie and the new stack frame's base will give the same result during the lifetime of the current function as both \_\_\_security\_cookie and EBP will stay the same during this time. This constant is then pushed to the stack as the first local variable.

In case a input buffer overflow vulnerability in the function is exploited to modify the return address stored on the stack, it will also overwrite the value of this first local variable.

```
.text:004010CC                 mov     ecx, [ebp+var_4]
.text:004010CF                 add     esp, 14h
.text:004010D2                 xor     ecx, ebp        ; StackCookie
.text:004010D4                 xor     eax, eax
.text:004010D6                 call    @__security_check_cookie@4 ; __security_check_cookie(x)
```

The above set of instructions, found at the end of the subroutine, loads the value of the first variable into ECX. XORs ECX & EBX, this operation should result in the \_\_\_security\_cookie value in ECX. It then makes EAX zero by XORing it with self and calls the function that checks if the value in ECX is correct or not. If the value in ECX is not correct an exception is raised and execution stops thus preventing return to unauthorized code.

### The Interesting Bits

The code below is responsible for printing the sentence, taking in user input and placing it in the relevant variable.

```
.text:004010A0                 push    offset _Format  ; "Hello World! This is the C Runtime Exam"...
.text:004010A5                 mov     [ebp+userChoice], 0
.text:004010AC                 call    _printf
.text:004010B1                 lea     eax, [ebp+userChoice]
.text:004010B4                 push    eax
.text:004010B5                 push    offset aD       ; "%d"
.text:004010BA                 call    _scanf_s
.text:004010BF                 push    [ebp+userChoice]
.text:004010C2                 push    offset aYourChoiceD ; "Your choice: %d"
.text:004010C7                 call    _printf
```

**.text:004010A0 :** Pushes the offset for the string to be printed onto the stack to pass it as an argument to the call instruction (.text:004010AC).

**.text:004010A5 :** Makes the value of the local variable userChoice zero.

**.text:004010AC :** Call to the \_printf function.

**.text:004010B1 :** Gets the address of the variable userChoice into eax.

**.text:004010B4 :** Pushes the address to the stack.

**.text:004010B5 :** Pushes "%d" to the stack.

**.text:004010BA :** Calls \_scanf\_s (a safer version of scanf) and uses the data pushed in above two instructions as the arguments for the subroutine.

The use of the address instead of just the value (at .text:004010B1) should remind you of the "**Pass by Reference**" concept in programming. Now you have seen how it works behind the scenes.

The last three instructions should now be easily understood.

### Epilogue

This little set of instructions at the end of the subroutine is responsible for cleaning stack and restoring registers as per the convention in use.

```
.text:004010DB                 mov     esp, ebp
.text:004010DD                 pop     ebp
.text:004010DE                 retn
.text:004010DE _main           endp
```

**.text:004010DB :** Makes ESP value equal to that of EBP, thereby, making the stack frame size zero agains.

**.text:004010DD :** Restores old stack base into EBP thereby restoring the old stack frame.

**.text:004010DE :** Return instruction, takes the old EIP from stack and restores it into EIP.

The last line is not an assembly instruction, it is an assembly directive here just for our reference... "endp" means end of procedure, in this case the procedure is \_\_main.

## Fin

I hope the concepts and the practical example was of help. In case you find any faulty explanations or mistakes just let me know in comments etc. and I will try to get them resolved ASAP.
