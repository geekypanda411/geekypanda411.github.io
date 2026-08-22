---
title: "X86-32Bit Assembly Basics Part 3: Some Important Registers, Caller-Save and Callee-Save Registers and The Stack and related Instructions"
date: 2020-04-28
categories: 
  - "assembly-x86-32bit"
tags: 
  - "assembly"
  - "geek"
  - "intel"
  - "kernel"
  - "linux"
  - "registers"
  - "stack"
  - "stack-frame"
  - "system"
  - "windows"
---

Till Now we have briefly gone through number systems, endianness, computing architecture types and data types. If you need more info on them you can simply google and you'll have all that you seek.

In this article we will be looking at Different registers in X86-32bit architecture and what their use should be as per Intel guidelines/suggestions. After that we will see what Caller save and Callee save registers mean and their significance. Following that we will come face to face with the Stack and two of its most used instructions, which you will see more of almost in every article from this point onward.

## **Registers in X86-32bit**

X86-32bit architecture uses a number of different registers for storing data, memory addresses, operands and results. Here we will look at the most important and commonly used registers and their suggested use cases. All these registers are 32 bit in size. A register can be used in whatever way the programmer wants but to standardize the usage and make reading assembly code more readable Intel publishes suggestions on how a particular register should be used and for what purpose.

    **EAX:** A general purpose register mostly used for storing function and instruction return and result values respectively.

    **EBX:** A general purpose register usually used for storing base pointers to a particular data structure etc.

    **ECX:** A general purpose register usually used for storing counter values in case of repetitive operations and loops.

    **EDX:** A general purpose register usually used for storing I/O pointers.

    **ESI:** A general purpose register usually used for storing source pointer for string operations.

    **EDI:** A general purpose register usually used for storing destination pointer for string operations.

    **ESP:** A general purpose register which is almost always used to store the pointer to the top of stack.

    **EBP:** A general purpose register which is almost always used to store the pointer to the base of stack.

    **EIP:** A special register which is not directly controllable and can only be edited using flow control instructions. It is one of the most important registers which contains the address of the next instruction to be executed.

    **EFLAGS:** It is a special purpose register used for storing status flag values and is updated after every instruction. Here is a diagrammatic representation of it.

\[caption id="attachment\_295" align="alignnone" width="960"\]![eflags\_better](images/eflags_better-e1588076932835.jpg) EFLAGS register X86-32bit\[/caption\]

Out of all these flags we only need to focus on the following few for now:

1. Zero Flag: ZF bit is set to 1 if the output of the currently executed instruction is 0 else it is changed to 0.
2. Sign Flag: SF bit is set to 1 if the output of current instruction is negative else it is changed to 0.
3. Carry Flag: CF bit is set to 1 if the current instruction causes a carry else it is changed to 0.
4. Parity Flag: PF bit is set to 1 if the instruction is working with even parity else it is changed to 0 when working with odd parity.
5. Overflow Flag: OF bit is set to 1 if the instruction result overflows i.e. has a size larger than what the concerned register can handle else it is changed to 0.
6. Auxiliary Flag: The Auxiliary flag is set to 1 if during an "add" operation there is a carry from the low nibble (lowest four bits) to the high nibble (upper four bits), or a borrow from the high nibble to the low nibble, in the low-order 8-bit portion, during a subtraction. Otherwise, if no such carry or borrow occurs, the flag is cleared or set to 0.

While these are all the main registers we will come across we still need to clear out a few things. Those familiar with programming know what a call is. A call is basically when a function passes on control to another function along with some parameters (not necessary). If this is carried out without much thought the data in registers put there by the caller function may get re-written over by the callee function which may lead to unforeseen issues when the control returns to the caller. To tackle this Intel has chosen the following convention dividing the responsibility of saving the data present in the registers among caller and callee.

**Caller-Save Registers:** These are the registers whose contents are saved to stack(imagine an actual stack in the literal sense of the word and saving on it) by the caller before it calls the function being called and after the control is returned to the caller restoring those saved values from stack (imagine picking them up from a literal stack) is also its responsibility. These registers are EAX,EDX,ECX.

**Callee-Save Registers:** These are registers whose contents are saved to stack by the function being called i.e. callee. Restoring them once the callee is ready to transfer control to the caller is also the responsibility of callee. These registers are EBP, EBX, ESI, EDI.

Although all the 10 above mentioned registers are 32 bit, they can be addressed as 16 bit just like the old days. The basic naming conventions for 32bit systems is EXX where E stands for extended differentiating them from their old 16bit counterparts i.e. XX. That means you can just use the lower 16bit of EAX by referring it as AX and similarly for other registers.

Also for some registers (AX,BX,CX,DX) you can go even further and address the lower 8 bit and upper 8 bit separately replacing X with L for lower 8 bit and with H for upper 8 bit e.g. AL represents the least significant 8 bits of EAX/AX(as it is same) while AH represent the Most significant 8 bits of AX (not EAX).

## **The Stack**

Stack is one of the most important parts of the architecture but before we discuss what it does, we need to see what it is. Those familiar with Data Structures will know what a stack is, basically a stack is a way of arranging data where newest data entries are accessed first i.e. Last In First Out. Imagine a stack of books, the book you keep last on the stack is the book you can access the fastest and with the most ease. The same is the case with the stack.![Composition with stack of books isolated on white](images/book-stack-purchased-istock-1020422670-1024x732-1-e1588083941897.jpg)

In X86 stack does the same thing for the most part, saves variable values, parameters, important memory addresses etc for fast access by CPU. It is also used to save register states when a function calls another function, thus allowing them to be restored improving continuity of execution. Stack exists on RAM and therefore the data in it is lost when power is lost to RAM.

A real world stack(of something) is different from stack implementation in X86. While a real world stack grows from a point of lower height to a point of more height, a stack in the X86 architecture behaves in the opposite way. Its base address (stored in EBP) i.e its starting point is at a higher memory address and as the stack fills its top address (stored in ESP) decreases. There fore subtracting a value from ESP (top address) and putting the result back in ESP increases the stack size while adding something to ESP and putting the result back to ESP decreases the stack size. But representations via diagrams may show a stack growing upwards or downwards and it all depends what side have they assumed has lower memory addresses.

\[caption id="attachment\_303" align="alignnone" width="720"\]![Process-memory-organization-and-the-stack-layout](images/process-memory-organization-and-the-stack-layout.png) Process Memory Representation (FP == Base of Current Frame, SP == Top of Current Frame)\[/caption\]

Now diving deeper, you can see a word "Frame" in the caption above and you may ask what is it? Well frame is basically a continuous area of the stack which is used by one and only one particular function, you can consider it like a private space for that function which exists as long as the function does not return (call is fine though as the control will return to the caller and the frame will be used again so it is kept.). A frame is set up when a function is called and doing that gracefully i.e. by preserving previous function's frame, is the task of the callee just like dismantling the frame is when the callee approaches return. Frames prevent mixing of variables and parameters of different functions allowing smoother operations. We will look into the stack in even more detail in future as and when we need to.

Now we need to look at two stack related operations that exist as an instruction in almost all popular instruction sets. We are talking about push and pop instruction.

INSTRUCTION NO. 1

    **PUSH:** A push instruction simply pushes a data value to the stack. The way it does so is by combining two operations into one instruction. First, it decrements ESP to extend stack and then saves the element there. Instruction Syntax:

push Register/Immediate/Memory Address(r/m32 or r/m16 form)

 

INSTRUCTION NO. 2

    **POP:** A pop instruction basically takes the top data entry of the stack and places it into desired location. This is done in a two staged process. First, Moves the data at the top of stack given by ESP to the desired location and then increments ESP to reduce the size of stack.

pop Register/Memory Address(r/m32 or r/m16 form)

 

Stack is managed not just with the help of these two instructions but also by manipulating ESP and EBP. We will look at these methods later. Push and Pop both can handle different sizes of data and memory addresses depending upon the need.

 

INSTRUCTION NO.3

    **XCHG:** We won't go into too much detail but as you may have guessed it exchanges the data present in destination with that in source and vice-versa. Its syntax:

xchg destination, source

destination = Register/Memory Address(r/m32 or r/m16 form)

source = Register/Memory Address(r/m32 or r/m16 form)

IMPORTANT POINT: Source and destination can not be memory addresses at the same time. Moving data from one memory address to the other in a single instruction is invalid operation.

INSTRUCTION NO.4

    **NOP:** NOP basically does nothing productive, it is simply used to provide padding at the start and end of functions and is extensively used in buffer overflows for improving exploit stability. In reality a nop instruction is just and "xchg eax,  eax", instruction syntax:

nop

 

That is all for this article, next time we will look at some more instructions, some conventions, addressing modes etc. Also if you missed the second part go [here](https://geekypandatales.wordpress.com/2020/04/05/x86-32bit-assembly-basics-part-2-brief-introduction-to-number-systems-endianness-computing-architecture-types-data-types/).

Thank You!

nop

nop

nop

ret
