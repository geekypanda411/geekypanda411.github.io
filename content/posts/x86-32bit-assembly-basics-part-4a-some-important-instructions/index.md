---
title: "X86-32Bit Assembly Basics Part 4a: Some Important Instructions"
date: 2024-06-01
categories: 
  - "assembly-x86-32bit"
  - "reverse-engineering"
tags: 
  - "32bit"
  - "assembly-x86"
  - "call"
  - "instruction-set"
  - "intel"
  - "leave"
  - "list"
  - "reference"
  - "ret"
---

This article is to be looked at in conjunction with the Part 4 which contains most of the concepts, whereas this acts more like a quick reference post.

The reason for this bifurcation being the ease of adding additional instructions, examples and interesting notes later on if the need be.

## Some Basic Instruction

### MOV Instructions

Moves data from source to destination.

**Syntax:**

```
mov dest, src
```

**Examples:**

```
mov EAX, 5h #Moves hexadecimal 5 into EAX.
```

```
mov ECX, [ESP] #Moves data at address in ESP to EAX.
```

```
mov [ESI + EAX], EBX #Moves from EBX to memory location.
```

```
mov EAX, [ESI + 4*EBX] 
```

The last example performs a calculation using the values in ESI & EBX registers the result of which is then used as data source memory address. If you have worked with an array, this may look familiar:

```
[<Base Address> + (<Element Size> * <Element Index>)]
```

**NOTE: For address calculation, at most two registers can be used, therefore the below move instruction would be considered invalid:**

```
mov EAX, [EBX + 4*ECX + ESI]
```

### LEA (Load Effective Address) Instruction

This is an interesting one. Sometimes you have to move around memory addresses instead of data and that is where LEA comes in. It takes the source value and puts it into destination, It does not care what data is present at the memory location pointed to by the source. Another use for LEA is to carry out mathematical calculations.

**Syntax:**

```
lea dest, src
```

**Examples:**

Consider the below mentioned C structure and pseudo-code:

```
//Structure Template
struct Rectangle
{
    int length;
    int breadth;
};
//Defining & Initializing array of structures with n elements
struct Rectangle rectangles[n] = {{l1,b1},{l2,b2},...{ln,bn}};
```

Assume that your task is to get the value of breadth for ith rectangle, your C code would look like:

```
int brd = rectangles[i].breadth;
```

If we assume that i is already in ECX, the base address for the array "rectangles" is already in EBX and the size of "int" on the system is 4Bytes (32 Bits) then the size of the structure is 8 bytes and this C code can be written as below in x86 assembly:

```
mov EAX, [EBX + 8*ECX + 4]
```

We will get "bi" in EAX as the outcome of the above instruction. Below is the descriptive version of the above memory calculation:

```
<Array Base Address> + <Struct Size>*<Value of i> + <Total Size of members before the desired member breadth>
```

This was to get the value of breadth, but what if you want to get the address of breadth for the ith rectangle? That is where LEA springs into action.

```
lea EAX, [EBX + 8*ECX + 4]
```

Here, the address for "bi" is calculated and put into EAX instead of the actual value.

Also, LEA has no way of verifying that it is working with addresses so it can also be used to perform mathematical operations sort of like the expression "x + 8y +4" and you can derive its value with the values for x & y (in this case EBX & ECX).

### ADD Instruction

It adds the source and destination data then places the results in destination. The source and destination can be a register or memory but as discussed earlier both can not be a memory address. The source can also be an immediate.

**Syntax:**

```
add dest, src
```

**Examples:**

add EAX, EBX #Means EAX = EAX + EBX

add \[EDI\],ESI #Means \[EDI\] = \[EDI\] + ESI

For more information, refer to [this](https://www.felixcloutier.com/x86/add).

### SUB Instruction

Subtracts the **source from destination** and places the results in destination.

**Syntax:**

sub dest, src

**Examples:**

sub EAX, EBX #Means EAX = EAX - EBX

For more information, refer to [this](https://www.felixcloutier.com/x86/sub).

### Increment & Decrement Instructions

As can be guessed, these instructions are used to increment or decrement values in registers or memory location. Both of these instruction preserve the state of Carry Flag.

**Syntax:**

inc dest

dec dest

**Examples:**

inc EAX

inc \[EDX\]

dec EAX

dec \[EDX\]

### Multiplication Instructions

These are used to multiply the contents of EAX register with the contents of provided register, memory or even the provided Immediate value. There are two specific instructions that we will look into:

**mul** This instruction is used for unsigned multiplication.

**Syntax:**

mul Register/Memory/Immediate

EDX:EAX := EAX\*(Register/Memory/Immediate)

EDX Stores the Most Significant 32bits of the output

EAX Stores the Least Significant 32bits of the output

**imul** This instruction is used for signed multiplication and has multiple forms:

**One-Operand Form:** Similar to mul:

imul Register/Memory/Immediate

EDX:EAX := EAX\*(Register/Memory/Immediate)

**Two-Operand Form:** Has a explicitly specified destination register and a source register, memory or immediate. The product, which is truncated to the size of destination, is stored in the destination register.

imul Register, Register/Memory/Immediate

Dest := Dest\*Src

**Note:** Since the output is not guaranteed to be correct (i.e. when the output size > dest size) due to truncation, it is important to be able to check if truncation has affected the output. This can be done by checking the Carry & Overflow flags. If the original result was larger than the destination size and was truncated, both the CF & OF are set to 1 else they are zero.

**Three-Operand Form:** Has one destination and two source operands and works a bit different from the other two.

imul Register, Register/Memory, Immediate

Dest := Src1\*Src2

Destination (1st Operand) can only be a register.

Source 1 can be a register or a memory location.

Source 2 can only be an immediate.

As is the case with Two-Operand form, the product of src1 and src2 is truncated if it is larger than the destination size and stored there.

### Division Instructions

These are used to perform division and as was the case with multiplication instructions these too are divided into instructions that handle signed and unsigned division.

**div** This is used to perform unsigned division.

**Syntax:**

div Register/Memory

Divides the 64bit Integer represented by EDX:EAX by the source. The quotient is stored in EAX while the remainder is stored in EDX. In case the quotient is larger than size of EAX or the source is zero a Divide Error is exception is raised.

**idiv** This is used to perform signed division and is similar to div.

**Syntax:**

idiv Register/Memory

Dividend = EDX:EAX

Divisor = Register/Memory

Quotient = EAX

Remainder = EDX

**Note:** The resultant quotient is rounded off towards zero.

### AND Instruction

Performs a **bitwise AND** operation on the source and destination operands. The result is stored in the Destination operand.

<figure>

| Bitwise AND | 0 | 1 |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | 0 | 1 |

<figcaption>

Bitwise AND Operation Chart

</figcaption>

</figure>

**Syntax:**

and Register/Memory, Register,Memory,Immediate

Dest := Dest and Src

**Examples:**

AND EAX, EDX

### OR Instruction

Performs a **bitwise OR** operation on the source and destination operands. The result is stored in the Destination operand.

<figure>

| Bitwise OR | 0 | 1 |
| --- | --- | --- |
| 0 | 0 | 1 |
| 1 | 1 | 1 |

<figcaption>

Bitwise OR Operation Chart

</figcaption>

</figure>

**Syntax:**

or Register/Memory, Register,Memory,Immediate

Dest := Dest or Src

**Examples:**

OR EAX, EDX

### XOR Instruction

Performs a logical Exclusive OR operation on destination and Source. The result is stored in the Destination operand.

<figure>

| Logical XOR | 0 | 1 |
| --- | --- | --- |
| 0 | 0 | 1 |
| 1 | 1 | 0 |

<figcaption>

Logical XOR Operation Chart

</figcaption>

</figure>

**Syntax:**

xor Register/Memory, Register/Memory/Immediate

Dest := Dest xor Src

**Example:**

xor EAX, EDX

**Note:** XOR is heavily used in encryption operations as well as for zeroing out registers.

xor EAX, EAX //Results in EAX becoming zero

This is more efficient than moving zero to EAX with a move instruction because the above xor instruction is only 2 bytes in size (opcode + operand), whereas the mov instruction for this operation would be 5 bytes in size.

### Logical, Arithmetic and Rotary Shift Instructions

These instructions shift the bits of the destination operand to left or right by the number of bits specified in second operand. In case where the second operand is not provided, the default value is 1 leading to 1-bit shifts.

#### SHR/SAR/SHL/SAL - Logical & Arithmetic Shifts

Right shifts are used as an efficient method for division by two whereas the left shifts are used as an efficient method for multiplication by two.

**SHR:** For Unsigned shifts. It clears the MSB. In case of 1-bit shifts, SHR sets the overflow flag to be the same as the MSB of the original unshifted value.

shr Register/Memory, Immediate/CL Register

CL == Lower 8bits of ECX Register

**SAR:** For Signed Shifts. Fills the MSB with the sign value of the original unshifted value. In case of 1-bit shifts, SAR sets the Overflow flag if the MSB of the result is same as the value of Carry flag i.e the most significant two bits of the original unshifted operand were same.

sar Register/Memory, Intermediate/CL Register

**SAL/SHL:** These are clubbed together because in essence, they perform the same operation i.e. shift the bits in destination operand to the left by the number specified by the count.

sal Register/Memory, Intermediate/CL Register

shl Register/Memory, Intermediate/CL Register

**Examples:**

Assume the following state:

EAX contains 0x8h (i.e 1000b in binary)

Instruction: shr EAX, 2

Resultant EAX: 0x2h (i.e. 10b in binary)

Carry Flag Value: 0

Overflow Flag Value: 0

Let us consider another example:

EAX contains 0xFFFFFFF0h (i.e. 1111 1111 1111 1111 1111 1111 1111 0000 in signed binary or -16 in Signed Decimal)

Instruction: sar EAX, 2

Resultant EAX:0xFFFFFFFC (i.e. 1111 1111 1111 1111 1111 1111 1111 1100 in signed binary & -4 in signed decimal)

Carry Flag Value: 0

Overflow Flag: 0

Sign Flag: 1

If for the above situation we had used the instruction "shr" the resultant EAX would have been: 0x3FFFFFFC (i.e. 0011 1111 1111 1111 1111 1111 1111 1100 in binary or 1073741820 in decimal)

Similarly, if for the above case we had used the instruction "sal" or "shl" then the result in EAX would have been: 0xFFFFFFC0 (i.e. 1111 1111 1111 1111 1111 1111 1100 0000 or -64 in decimal)

#### ROR/ROL/RCL/RCR - Rotating Shifts

These rotate the bits of the destination operand by the number of bits specified in the second operand either towards left or right depending on the instruction. The count is masked to 5 bits (in 32 bit systems & 6 bits in 64 bit systems) i.e. the max number of bits that will be shifted in a single instruction would be 31 for 32-bit systems.

**ROR/ROL:** In case of ROL the bits are shifted to the left and the MSB is rotated to the LSB position whereas in case of ROR the bits are shifted to right and the LSB is rotated to the MSB. Both are kind of like a Merry-Go-Round :-). In both cases a copy of the rotated bit is saved in the Carry Flag.

ror Register/Memory, Immediate/CL Register

rol Register/Memory, Immediate/CL Register

**RCR/RCL:** While the basic shifting and rotating here happens just like ROR/ROL the RCR/RCL instructions also include the Carry Flag in the mix. RCR shifts the CF value to the MSB of destination and the LSB of destination into CF. On the same lines, RCL shifts the MSB of destination into CF and the original CF value into LSB of the destination.

The rotate instructions are old and primarily used in hashing/Cyclic Redundancy Checks etc. operations.

**Note:** If you see an assembly block that has multiple shifts and XOR instructions, chances are it is doing something related to cryptography.

### Jump Instructions

These are responsible for controlling the execution flow and there are two main types of jump instructions: Conditional & Unconditional jumps.

**Unconditional Jump:** In this case the execution directly jumps to the target without any (you guessed it!) condition checks.

jmp Immmediate/Register/Memory Location

These just replace the current value of EIP with the target.

**Conditional Jumps:** These jumps only result in a jump if the condition specified by the mnemonic is met. I will not list all of them here since there are a lot of them but the general format is provided below.

jcc Immediate/Register/Memory Location

Here, cc can be replaced with one or two alphabets depending on the instruction e.g. jne, jno, je, jc etc. For a full list of these instruction and their description check out [this](http://unixwiz.net/techtips/x86-jumps.html) page.

These check the condition first and if it is met then the current value in EIP is replaced with the target.

### CALL & RET Instructions

**CALL:** It saves the current procedure's (assembly function sort of...) information on the stack and branches into the called assembly code specified by the target address provided to the call instruction as an operand.

call Immediate/Register/Memory Location

You can refer to [this](https://www.felixcloutier.com/x86/call) for more details.

Primarily, the call instruction does these two things:

1. Saves the current EIP to the stack.

3. Loads the provided address into EIP.

Once EIP has the new address the execution moves to that address.

**RET:** The return instruction is responsible for bringing execution flow out of a subroutine/procedure. It restores the EIP value (put on stack by the CALL instruction) into EIP register, thereby taking execution back to the instruction after the most recent call instruction.

### Enter & Leave Instructions

**ENTER:** This x86 instruction is used to create stack frame and basically does what a set of instructions do. You will rarely find this in a compiled binary as its performance is not great.

enter <Size to allocate on stack>, <Nesting levels>

Even if you do find it, you will see it being used in a way where the second parameter (Nesting Levels) is zero. In such a use case the instruction:

enter x, 0

basically becomes:

```
push    ebp //Save Old Stack Frame Base
mov     ebp, esp //New Stack Frame Base = Old Stack Top
sub     esp, n //Allocate space in the stack frame
```

As can be observed since this instruction is used to set up stack frame, you will find it to be the very first instruction in a procedure. For more information on the second parameter and its use, check out [this article](https://devblogs.microsoft.com/oldnewthing/20231211-00/?p=109126) from Microsoft.

**Leave:** Leave is to Enter, what Ret is to Call. It de-allocates the stack space allocated by the enter instruction and helps in restoring EBP & ESP such that the stack frame of the calling function is restored.

leave

Is equivalent to:

```
mov    esp, ebp
pop    ebp
```

The leave instruction from a performance point of view is fine and therefore you may find it in compiled binary depending upon the compiler. As it restores the calling function's stack frame, you will find it used just above the RET instruction.

In case you want to get more details on the instructions, you can always refer to the Intel x86 Manual or a more friendly list of instructions [here](https://www.felixcloutier.com/x86/).
