---
title: "PE Headers and Why?"
date: 2025-10-14
categories: 
  - "malware-analysis"
  - "reverse-engineering"
tags: 
  - "assembly-language"
  - "compiler"
  - "computer-science"
  - "cybersecurity"
  - "dll"
  - "dos-stub"
  - "executable"
  - "iat"
  - "import-address-table"
  - "linker"
  - "nt-headers"
  - "pe-file-format"
  - "pe-header"
  - "pe-bear"
  - "programming"
  - "section-table"
  - "software-development"
  - "technical-tutorial"
  - "technology"
  - "win32"
  - "windows"
  - "windows-internals"
  - "x64dbg"
cover:
  image: "images/art_import_file_ilt.png"
---

Hello all, its been so long since I last published something. Lots of changes and constraints, but here I am back again and this one is for the "**Commander of the North Legions**" fair winds and following seas, all the best and see you soon.

This time we are going to hit some headers and score some goals. This one has more than usual number of xrefs, joke attempts and quasi emotional rants etc. I hope you power through and as always all feedback (harsh or soft, good or bad, light or heavy) is more than welcome.

## What is a Header?

Header in simplest terms refers to the data at the starting of a data blob either being stored or transmitted. In a Portable Executable file though, a header is the data at the starting of the executable that contains additional metadata to help the program (whose executable we are looking at) be loaded into memory and be run as a process or as part of another process.

## Portable Executable? What is that?

Portable executable file format is the standard file format used by windows for executable, object code, DLLs etc. It is a data structure that defines where and how data related to above mentioned file types would be arranged.

It is called portable not because the resulting executable is CPU Agnostic, Architecture Agnostic and/or windows version agnostic but because the format (PE) can define executables across these boundaries. So the executable may not run because the newer windows version does not have a specific DLL (I am looking at you GTA San-Andreas and Windows 10 Duo) or some other issue, but the executable will still be considered valid from a structure point of view if it conforms to the PE structure, although the process loading procedure may not finish the way you want it to.

We will get into a bit more detail with regards to the Windows Loading process a little bit later in the article but for now a brief list to show you why PE Headers are valuable.

1. User double clicks on an executable, File Explorer (explorer.exe) calls [CreateProcessW](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw) API (Unicode Version).

3. Windows then will create a data structure in kernel, called [EPROCESS](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/eprocess#eprocess) block, set a unique PID, the parent process value etc.

5. Windows then creates a process, prepares the virtual memory, creates a user-mode data structure Process Environment Block (PEB) to store necessary information and loads ntdll.dll and kernel32.dll (most of the times).

7. Then the loader parses the header to gather information critical to properly map the executable file into memory and ensure execution of code in order and environment expected by the developer.

9. Based on information obtained from the header, the windows loader maps the relevant parts of executable into relevant virtual memory chunks.

11. Based on the information from the header, loader identifies what DLLs and their respective functions need to be loaded into process memory and post loading it saves the address of all imported APIs into the import table of the loaded executable i.e. in memory.

13. If the executable could not be loaded at its desired base address (which is mentioned in the headers) the loader needs to fix absolute addresses present in the executable, the data in ".reloc" section helps the loader find values that need to be fixed and fix them based on the difference between current base address and expected base address.

15. Windows creates the first thread in the process starting at the entry point (mentioned in the header) or the TLS Callbacks (also mentioned in header) first and then entry point.

The loading process described above tells you how important of a part the PE header plays.

## The Headers

PE files do not have a single header, instead it has multiple like an Onion and each header contributes something useful to the execution. Below is a ordered list of headers we will go through in much more detail:

- MZ Header (Initials of Mark Zbikowski, leading dev of MS-DOS)

- DOS Stub (Not an Actual Header but Hey!)

- Rich Header (Too Rich to be there in every EXE!)

- PE Header
    - File Header
    
    - Optional Header (Not So Optional)

- Section Table

Now we take a small detour (not one from detours library), the PE header as with any concept/theory/technology builds upon the shoulders of existing giants, in this case it was COFF or Common Object File Format. COFF was brought into the Unix world to replace the well known "a.out" format and solved various problems with the format. Microsoft's PE File format takes the File Header, Relocation process, Concept of Sections from the COFF specification, mixes some windows specific components to it and is considered as a Windows specific extension of the COFF specification.

Unix later moved onto the ELF format (which too will be the topic of our discussion soon, not in this article though), which was a rewrite from the ground up.

### MZ Header

The MZ Header is a relic from the past which still exists because of compatibility reasons. While someone looking at this from a non technology background might think "Why is it still there?" we have to understand that however sudden a technology shift might appear on consumer side, it is always gradual and for a company like Microsoft developing an OS like Windows shifting from MS-DOS, it would be detrimental to just throw away compatibility in name of reducing size or removing bloat.

Therefore, while the MZ Header is somewhat useless in the modern windows environment, you strip it out of a modern executable and that thing will not work.

Below we have a list of various fields in the MZ Header data structure but for modern systems only the fields colored Red matter.

| **Offset (Decimal)** | **Field** | **Size** | **Description** |
| --- | --- | --- | --- |
| **0** | **Signature** | **word** | **0x5A4D (ASCII** **for MZ)** |
| 2 | Extra Bytes | word | Bytes in last page. |
| 4 | Pages | word | No. of whole/partial pages. |
| 6 | Relocation Items | word | No. of entries in Relocation Table |
| 8 | Header Size | word | No. of paragraphs taken by header. |
| 10 | Minimum Allocation | word | No. of paragraphs required by the program. |
| 12 | Maximum Allocation | word | The number of paragraphs requested by the program. |
| 14 | Initial Stack Segment Address | word | Relocatable segment address for SS. |
| 16 | Initial Stack Pointer Value | word | Initial value of Stack Pointer |
| 18 | Checksum | word | Sum of All other words + Checksum should be zero |
| 20 | Initial Instruction Pointer Value | word | Initial Value of Instruction Pointer |
| 22 | Initial Code Segment | word | Relocatable Segment address for CS |
| 24 | Relocation Table Offset | word | Absolute offset to relocation table in the file. |
| 26 | Overlay | word | Value used for overlay management. |
| 28 | Reserved | qword |  |
| 36 | OEM Identifier | word | Could have name but is generally Zeroes |
| 38 | OEM Info | word | Could have name but is generally Zeroes |
| 40 | Reserved | 20 Bytes |  |
| **60** | **PE Header Start Address** | **dword** | **Starting address of the PE Header** |

![](images/art_headers_mz.png)

Above, is a sample "Hello World" executable's MZ Header. The Red ones are the one that modern windows loader cares about, Blue ones are other header entries that have lost their relevance and black ones are the reserved entries. Note the last entry "**e\_lfanew**", Its value being "**0x000000D8**", the offset to PE Header.

Before we talk about the "Red" ones, let us clear some air regarding paragraph, page, word etc. or this might just seem like an English essay quality check discussion.

All of these are units (loosely used) of data size like a dozen means 12 of x. Some of these are no longer used while others have become much more nuanced and their value depends on the OS-CPU-ISA combination and even then it can be different based on configuration. Most sizes given below are specific to MZ Header and the systems (MS-DOS) that ran these applications.

| **Unit** | **Data Size (Bytes)** |
| --- | --- |
| Paragraph | 16 Bytes |
| Page | 512 Bytes |
| word | 2 Bytes |
| dword | 4 Bytes |
| qword | 8 Bytes |

Another interesting thing to note here is the presence of "Relocation" related fields. So are these related to the current ways of relocation (using the .reloc section etc.)?

The answer is No, they are not. These relate to relocation as used in the good old times when your CPU was 16-Bit and had no "Security Guardrails" whatsoever, ran every program in real mode and a single badly coded executable could crash the system to oblivion.

![](images/real_mode_is_real.jpg)

Finally, coming to the relevant parts of MZ header i.e. the first and last entry.

![](images/loaderonlywantstwothingsedit1.jpg)

These two are the only entries modern windows loader cares about.

- The loader first checks the first two bytes and if they are not "0x4D" and "0x5A" then it does not load the executable at all because from the loader's point of view, this is not an executable.

- If the first two bytes are what it expects them to be, then it jumps to the last field at the offset of 60 Bytes, reads the 4 Byte address to the PE header and moves on.

### DOS Stub

This is basically a small MS-DOS program that prints "This program cannot be run in DOS mode." and exits gracefully (this is default behavior but can be altered). Because there was a time when both DOS and Windows existed side by side (Believe me, I am that Old!). To prevent PE files from destroying DOS systems Microsoft included this stub so that MS-DOS would not just go on executing bytes of PE Header thinking it is code.

![](images/art_headers_dosstub.png)

So a PE File has a full MZ Header and a MS-DOS program in it? Yes and below is what would happen if you try to run a PE File in MS-DOS environment:

1. The first two bytes ASCII for "MZ" are validated.

3. Memory is allocated and relevant parts (relevant to MS-DOS based on the MZ Header Values) of the file are loaded.

5. Loader reads address to relocation table and number of relocation entries to fix the addresses.

7. Uses Initial Stack Segment address, Initial Stack Pointer Address values from MZ Header to set up stack as expected by the program.

9. Using the values from Initial Code Segment address and Initial Instruction Pointer it obtains the entry point, which in this case would point to the starting of the DOS Stub and not to a fancy C main function.

11. Loader performs a Far jump to the identified entry point and the DOS Stub execution starts.

13. Then comes the execution of below assembly which prints out the famous last words of any PE file on a MS-DOS platform after which it exists.

```
MOV AH, 09h //09 is the MS-DOS interrupt code to print string.
MOV DX, offset_to_message //Loads string offset into memory.
INT 21h //Calls main MS-DOS API which looks at 09h and starts "printing string" at "offset_to_message"
MOV AX, 4C01h //Places 0x4C in AH which corresponds to MS-DOS function "Terminate with Return Code" and 0x01 in AL which corresponds to the error code.
INT 21h //Again MS-DOS API is called and the program exits.
```

This may be useless now, but it makes me happy to know that no computer running MS-DOS will self-implode if asked to run a PE file. Just because they did not move forward with time does not mean they should crash, however, please update!

### Rich Header

A header so Rich and powerful even Microsoft fears writing about it. Yes, it is undocumented and all we know about it comes from research done by some amazing people.

![](images/art_headers_rich.png)

But what we do know is very interesting.

- It is not part of the official PE specification and only appears when you use Microsoft's tool chain (a set of tools you use to compile link etc.) to build.

- It starts from the end of DOS Stub and goes on until the start of the PE Header.

- It contains the "Rich" keyword (Outlined by Red Rectangle), followed by a dword (Outlined by Black Rectangle) and then padding of zeroes.

- If you XOR the data (Outlined by Yellow Rectangle) from the start of this header to the point where "Rich" starts with the dword (4 Bytes) immediately after "Rich" you get a data blob that starts with "DanS".

- This data blob records the Product ID its Build Number and the number of times it was used in the build process.

The significance? Well, if the Rich header is present it tells you the file was compiled using Microsoft Tool chain and if you further XOR and parse the information you can use the Product ID and Build Number to create correlations for things like malware attribution etc. For a wonderful study of Rich header and also to see the research process in action (through words) refer to [this](https://www.ntcore.com/files/richsign.htm) insightful article.

### PE Header

We have finally reached the portion that starts mattering much more to the modern windows loader. From a programming point of view the PE Header is a struct of type "\_IMAGE\_NT\_HEADERS" with its first member being a signature with value "PE\\0\\0" or "0x00004550" (Basically ASCII for PE and two Nulls). The second member is a struct of type "\_IMAGE\_FILE\_HEADER" which you may more commonly know as PE File Header, the third member is a struct of type "\_IMAGE\_OPTIONAL\_HEADER" which is more commonly known as PE Optional Header. We will look at the two Separately and for now drop the "Programmatic" POV.

#### PE File Header

Let us look at the members:

1. **"Machine"** > Size - 2Bytes > Identified target CPU Architecture:

- 0x014c - **IMAGE\_FILE\_MACHINE\_I386**: Intel 386 or compatible (x86 32-bit)

- 0x8664 - **IMAGE\_FILE\_MACHINE\_AMD64**: x64 (64-bit)

- 0xAA64 - **IMAGE\_FILE\_MACHINE\_ARM64**: ARM64 (64-bit)

2. **"NumberOfSections"** > Size - 2Bytes > The total count of sections in the file (e.g., .text, .data, .rsrc). This value determines the size of the Section Table that follows the Optional Header. The loader uses it to identify how many sections entries to read.

3\. **"TimeDateStamp"** > Size - 4Bytes > Indicates when the file was created by the linker. Represented as the number of seconds since the Unix epoch (January 1, 1970). It should not be relied upon as it can be manipulated.

4\. **"PointerToSymbolTable"** > Size - 4Bytes > A pointer to a debug symbols table. However, in modern PE files all debug information is kept in a separate PDB file and therefore the field no longer holds any value, at least in the PE executable. COFF still uses it.

5\. **"NumberOfSymbols"** > Size - 4Bytes > Number of entries in the symbol table refered to by the "PointerToSymbolTable". Not so useful in case of PE files.

6\. **"SizeOfOptionalHeader"** > Size - 2Bytes > This is an important field and as the name suggests, it tells the loader how large the optional header is going to be. (Spoiler Alert) Since the Optional header varies in size for 32 Bit and 64 Bit architectures.

7\. **"Characteristics"** > Size - 2Bytes > A set of flags that define the attributes of the file. The value is a bitmask, where different bits represent different properties. Below are all the values and to have multiple you need to bitwise OR them together. (Table Source: [Microsoft](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format#characteristics))

| Flag | Value | Description |
| --- | --- | --- |
| IMAGE\_FILE\_RELOCS\_STRIPPED | 0x0001 | Image only, Windows CE, and Microsoft Windows NT and later. This indicates that the file does not contain base relocations and must therefore be loaded at its preferred base address. If the base address is not available, the loader reports an error. The default behavior of the linker is to strip base relocations from executable (EXE) files. |
| IMAGE\_FILE\_EXECUTABLE\_IMAGE | 0x0002 | Image only. This indicates that the image file is valid and can be run. If this flag is not set, it indicates a linker error. |
| IMAGE\_FILE\_LINE\_NUMS\_STRIPPED | 0x0004 | COFF line numbers have been removed. This flag is deprecated and should be zero. |
| IMAGE\_FILE\_LOCAL\_SYMS\_STRIPPED | 0x0008 | COFF symbol table entries for local symbols have been removed. This flag is deprecated and should be zero. |
| IMAGE\_FILE\_AGGRESSIVE\_WS\_TRIM | 0x0010 | Obsolete. Aggressively trim working set. This flag is deprecated for Windows 2000 and later and must be zero. |
| IMAGE\_FILE\_LARGE\_ADDRESS\_AWARE | 0x0020 | Application can handle > 2-GB addresses. |
|  | 0x0040 | This flag is reserved for future use. |
| IMAGE\_FILE\_BYTES\_REVERSED\_LO | 0x0080 | Little endian: the least significant bit (LSB) precedes the most significant bit (MSB) in memory. This flag is deprecated and should be zero. |
| IMAGE\_FILE\_32BIT\_MACHINE | 0x0100 | Machine is based on a 32-bit-word architecture. |
| IMAGE\_FILE\_DEBUG\_STRIPPED | 0x0200 | Debugging information is removed from the image file. |
| IMAGE\_FILE\_REMOVABLE\_RUN\_FROM\_SWAP | 0x0400 | If the image is on removable media, fully load it and copy it to the swap file. |
| IMAGE\_FILE\_NET\_RUN\_FROM\_SWAP | 0x0800 | If the image is on network media, fully load it and copy it to the swap file. |
| IMAGE\_FILE\_SYSTEM | 0x1000 | The image file is a system file, not a user program. |
| IMAGE\_FILE\_DLL | 0x2000 | The image file is a dynamic-link library (DLL). Such files are considered executable files for almost all purposes, although they cannot be directly run. |
| IMAGE\_FILE\_UP\_SYSTEM\_ONLY | 0x4000 | The file should be run only on a uniprocessor machine. |
| IMAGE\_FILE\_BYTES\_REVERSED\_HI | 0x8000 | Big endian: the MSB precedes the LSB in memory. This flag is deprecated and should be zero. |

![](images/art_headers_pe_header.png)

From our Sample executable, The blue outlined Hex translates to "0x00004550" or in ASCII "PE". If you look at the address where it all starts, it is "0xD8" as mentioned by last field of MZ Header. The large green outlined section is the Optional Header. The red outlined entries belong to the File Header and are as below (in order):

1. "Machine": "0x8664": Targets x64 Architecture.

3. "NumberOfSections": "0x05": Total 5 Sections. So the total size of Section Header will be 5\*(Size of Each Section Entry or 40 Bytes).

5. "TimeDateStamp": "0x68EB6401": Translates to "1760257025" in terms of epoch seconds. Which then translates to "12th October 2025, 8:17:05 AM" which is true, for this executable at least.

7. "PointerToSymbolTable": Set to 0.

9. "NumberOfSymbols": Set to 0.

11. "SizeOfOptionalHeader": "0xF0": Translates to "240" Bytes. Which, if you multiply the number of rows (15) and number of columns (16) in the green outlined Optional Header turns out to be 240 Bytes.

13. "Characteristics": "0x0022": This is a combination of "IMAGE\_FILE\_EXECUTABLE\_IMAGE" (i.e. 0x02) and "IMAGE\_FILE\_LARGE\_ADDRESS\_AWARE" (i.e. 0x20).

Now as for the significance, the PE File Header tells the loader about the kind of file it is going to execute (or not), If the characteristics do not have "IMAGE\_FILE\_EXECUTABLE\_IMAGE" the loader will assume (and correctly so) that the file is not executable and will not execute it.

#### PE Optional Header

The optional header has a combination of fields standard to COFF Specification and some windows specific fields, then there is the elephant in the header known as Data Directories.

From a significance perspective, this is as important as non-executable data gets. While the next few tables may look dry, we will link them into the windows loading process.

Standard COFF Fields:

| Offset | Size | Field | Description |
| --- | --- | --- | --- |
| 0 | 2 | Magic | The unsigned integer that identifies the state of the image file.   \- 0x10B: PE32 File.   \- 0x107: For a ROM image.   \- 0x20B: For a PE32+ file. (x64) |
| 2 | 1 | MajorLinkerVersion | The linker major version number. |
| 3 | 1 | MinorLinkerVersion | The linker minor version number. |
| 4 | 4 | SizeOfCode | The sum of size of all code sections, if there are multiple sections. |
| 8 | 4 | SizeOfInitializedData | The sum of size of all data sections, if there are multiple data sections. |
| 12 | 4 | SizeOfUninitializedData | The sum of size of all uninitialized data sections, if there are multiple sections. |
| 16 | 4 | AddressOfEntryPoint | The RVA to the first instruction to be executed.   \- For device drivers, this is the address of the initialization function.   \- Optional for DLLs. |
| 20 | 4 | BaseOfCode | The RVA to the beginning-of-code section. |

PE32 Executables (32 Bit) have the following additional field:

| Offset | Size | Field | Description |
| --- | --- | --- | --- |
| 24 | 4 | BaseOfData | The RVA to the beginning-of-data section. |

Windows Specific Fields:

| Offset (PE32/ PE32+) | Size (PE32/ PE32+) | Field | Description |
| --- | --- | --- | --- |
| 28/24 | 4/8 | ImageBase | The preferred address of the first byte of image when loaded into memory; must be a multiple of 64 K.   \- Default for DLLs is 0x10000000. \- Default for Windows CE EXEs is 0x00010000. \- Default for other Windows executables is 0x00400000. |
| 32/32 | 4 | SectionAlignment | The alignment (in bytes) of sections when they are loaded into memory.   \- It must be greater than or equal to FileAlignment.   \- The default is the page size for the architecture. |
| 36/36 | 4 | FileAlignment | The alignment factor (in bytes) that is used to align the raw data of sections in the image file.   \- The value should be a power of 2 between 512 and 64 K, both inclusive.   \- The default is 512. \- If the SectionAlignment is less than the architecture's page size, then FileAlignment must match SectionAlignment. |
| 40/40 | 2 | MajorOperatingSystemVersion | The major version number of the required operating system. |
| 42/42 | 2 | MinorOperatingSystemVersion | The minor version number of the required operating system. |
| 44/44 | 2 | MajorImageVersion | The major version number of the image as per the Dev. |
| 46/46 | 2 | MinorImageVersion | The minor version number of the image as per the Dev. |
| 48/48 | 2 | MajorSubsystemVersion | The major version number of the subsystem. |
| 50/50 | 2 | MinorSubsystemVersion | The minor version number of the subsystem. |
| 52/52 | 4 | Win32VersionValue | Reserved, must be zero. |
| 56/56 | 4 | SizeOfImage | The size (in bytes) of the image, including all headers, as the image is loaded in memory. It must be a multiple of SectionAlignment. |
| 60/60 | 4 | SizeOfHeaders | The combined size of an MS-DOS stub, PE header, and section headers rounded up to a multiple of FileAlignment. |
| 64/64 | 4 | CheckSum | The image file checksum.   \- The following are checked for validation at load time:   \- All drivers   \- DLLs loaded at boot time.   \- DLLs loaded into a critical Windows process. |
| 68/68 | 2 | Subsystem | The subsystem that is required to run this image. |
| 70/70 | 2 | DllCharacteristics | A set of flags indicating DLL/EXE properties, often related to security (e.g., ASLR and DEP compatibility). |
| 72/72 | 4/8 | SizeOfStackReserve | The size of the stack to reserve. Made available one page at a time until the reserve size is reached. |
| 76/80 | 4/8 | SizeOfStackCommit | The size of the stack to commit. |
| 80/88 | 4/8 | SizeOfHeapReserve | The size of the local heap space to reserve. Made available one page at a time until the reserve size is reached. |
| 84/96 | 4/8 | SizeOfHeapCommit | The size of the local heap space to commit. |
| 88/104 | 4 | LoaderFlags | Reserved, must be zero. |
| 92/108 | 4 | NumberOfRvaAndSizes | The number of data-directory entries in the remainder of the optional header. |

Windows Subsystem Values >

| Constant | Value | Description |
| --- | --- | --- |
| IMAGE\_SUBSYSTEM\_UNKNOWN | 0 | An unknown subsystem |
| IMAGE\_SUBSYSTEM\_NATIVE | 1 | Device drivers and native Windows processes |
| IMAGE\_SUBSYSTEM\_WINDOWS\_GUI | 2 | The Windows graphical user interface (GUI) subsystem |
| IMAGE\_SUBSYSTEM\_WINDOWS\_CUI | 3 | The Windows Console subsystem |
| IMAGE\_SUBSYSTEM\_OS2\_CUI | 5 | The OS/2 character subsystem |
| IMAGE\_SUBSYSTEM\_POSIX\_CUI | 7 | The Posix character subsystem |
| IMAGE\_SUBSYSTEM\_NATIVE\_WINDOWS | 8 | Native Win9x driver |
| IMAGE\_SUBSYSTEM\_WINDOWS\_CE\_GUI | 9 | Windows CE |
| IMAGE\_SUBSYSTEM\_EFI\_APPLICATION | 10 | An Extensible Firmware Interface (EFI) application |
| IMAGE\_SUBSYSTEM\_EFI\_BOOT\_ SERVICE\_DRIVER | 11 | An EFI driver with boot services |
| IMAGE\_SUBSYSTEM\_EFI\_RUNTIME\_ DRIVER | 12 | An EFI driver with run-time services |
| IMAGE\_SUBSYSTEM\_EFI\_ROM | 13 | An EFI ROM image |
| IMAGE\_SUBSYSTEM\_XBOX | 14 | XBOX |
| IMAGE\_SUBSYSTEM\_WINDOWS\_BOOT\_APPLICATION | 16 | Windows boot application. |

DLL Characteristics >

| Constant | Value | Description |
| --- | --- | --- |
|  | 0x0001 | Reserved, must be zero. |
|  | 0x0002 | Reserved, must be zero. |
|  | 0x0004 | Reserved, must be zero. |
|  | 0x0008 | Reserved, must be zero. |
| IMAGE\_DLLCHARACTERISTICS\_HIGH\_ENTROPY\_VA | 0x0020 | Image can handle a high entropy 64-bit virtual address space. |
| IMAGE\_DLLCHARACTERISTICS\_   DYNAMIC\_BASE | 0x0040 | DLL can be relocated at load time. |
| IMAGE\_DLLCHARACTERISTICS\_   FORCE\_INTEGRITY | 0x0080 | Code Integrity checks are enforced. |
| IMAGE\_DLLCHARACTERISTICS\_   NX\_COMPAT | 0x0100 | Image is NX compatible. |
| IMAGE\_DLLCHARACTERISTICS\_ NO\_ISOLATION | 0x0200 | Isolation aware, but do not isolate the image. |
| IMAGE\_DLLCHARACTERISTICS\_ NO\_SEH | 0x0400 | Does not use structured exception (SE) handling. No SE handler may be called in this image. |
| IMAGE\_DLLCHARACTERISTICS\_ NO\_BIND | 0x0800 | Do not bind the image. |
| IMAGE\_DLLCHARACTERISTICS\_APPCONTAINER | 0x1000 | Image must execute in an AppContainer. |
| IMAGE\_DLLCHARACTERISTICS\_ WDM\_DRIVER | 0x2000 | A WDM driver. |
| IMAGE\_DLLCHARACTERISTICS\_GUARD\_CF | 0x4000 | Image supports Control Flow Guard. |
| IMAGE\_DLLCHARACTERISTICS\_ TERMINAL\_SERVER\_AWARE | 0x8000 | Terminal Server aware. |

Let us look at our sample executable and its optional header, since we know (from the previous image) it is a PE32+ File, we will follow the header size and spec for that to break down the below header values:

![](images/art_headers_pe_header_optional.png)

1. "Magic": "0x020B": Indicates a PE32+ File.

3. "MajorLinkerVersion": "0x0E": Major Linker Version 15

5. "MinorLinkerVersion": "0x2C": Minor Linker Version 44

7. "SizeOfCode": "0x200": 512 Bytes

9. "SizeOfInitializedData": "0x0C00": 3072 Bytes

11. "SizeOfUninitializedData": "0": 0 Bytes

13. "AddressOfEntryPoint": "0x00001080":RVA to the Entry Point.

15. "BaseOfCode": "0x00001000": RVA to the first instruction.

17. "ImageBase": "0x0000000140000000": Desired address of where the image should be loaded.

19. "SectionAlignment": "0x1000": Sections should be loaded in memory regions with size as a multiple of 4096 Bytes.

21. "FileAlignment": "0x200": Each section's raw data should be aligned into storage sections of size in multiple of 512 Bytes.

23. "MajorOperatingSystemVersion": "0x6" & "MinorOperatingSystemVersion": "0x0": Corresponds to Windows Vista, but I compiled this executable for Windows 10 using latest MSVC and on Windows 11.. Sooo What's the issue here? Well, Microsoft decided that until a Native application specifically uses features specific to Windows OS versions higher than Vista the two version fields will be kept at 6.0 . Another reason is compatibility... Changing these to a higher version results in older windows versions to not load the executable thinking its not compatible. While it may very well be the case but not always.

25. "MajorImageVersion" & "MinorImageVersion": "0x0": This being zero is on me ;-p . These are decided by developers and I clearly am not one.

27. "MajorSubsystemVersion": "0x6" & "MinorSubsystemVersion": "0x0": Again this comes down to compatibility. Please note, this is different from the "Subsystem" field we will see soon.

29. "Win32VersionValue": "0x0": Zero as per spec.

31. "SizeOfImage": "0x6000": Comes out to be 24576 Bytes in memory. This will be different from actual file size and size of disk as this size includes size of all sections as in memory, some of these in file are zero. Also the section alignment kicks in here, If you see Section Alignment is set to 4096 Bytes, however, file alignment is set to be 512 Bytes.

33. "SizeOfHeaders": "0x400": Translates to 1024 Bytes.

35. "CheckSum": "0x0": This is zero because MSVC does not think my executable is worthy of it.

37. "Subsystem": "0x3": This is the subsystem we can check against the table above and it turn out to be "IMAGE\_SUBSYSTEM\_WINDOWS\_CUI" which basically means Windows Console applications.

39. "DllCharacteristics": "0x8160": Just to address the confusion, this field is not limited to DLLs and EXEs also have this. In case of my executable, this translates to "IMAGE\_DLLCHARACTERISTICS\_ TERMINAL\_SERVER\_AWARE" ("0x8000") & "IMAGE\_DLLCHARACTERISTICS\_  
     NX\_COMPAT" ("0x100") & "IMAGE\_DLLCHARACTERISTICS\_  
     DYNAMIC\_BASE" ("0x40") & "IMAGE\_DLLCHARACTERISTICS\_HIGH\_ENTROPY\_VA" ("0x20").

41. "SizeOfStackReserve": "0x100000": The size to reserve for stack. Translates to 1048576 Bytes. This is a contiguous virtual address space, not all of it is backed by actual physical memory. It exists so that if the application needs more space than already committed (i.e. usable, backed by actual physical memory), it can be made available.

43. "SizeOfStackCommitted": "0x1000": The initial size of stack to commit (i.e. to make available for use by backing it with a physical memory page(s)). Translates to 4096 Bytes.

45. "SizeOfHeapReserve": "0x100000": Translates to 1048576 Bytes.

47. "SizeOfHeapCommit": "0x1000": Translates to 4096 Bytes.

49. "LoaderFlags": "0": Zero as per spec.

51. "NumberOfRvaAndSizes": "0x10": Number of Data Directory entries, at present fixed at 16.

Immediately after previously discussed fields is a set of 16 entries that together form the Data Directory. Each entry is a data structure with an RVA (4Bytes, In case of Certificate Table it is an Offset) to the respective Data and the associated size of that data represented as a 4 Byte value, a total of 8 Bytes.

This is where the waters get muddy. How this data is parsed, depends on what kind of data it is. The PE format specifies 16 types but which one of these will be there in an executable depends on the executable. Although, just because a data blob does not exist in current executable does not mean its corresponding entry won't exist, it exists but its RVA value is set to "0". This means that the data directory array has a fixed size of 128 Bytes.

Regarding the "NumberOfRvaAndSizes" field, you may be thinking what is the point of it? If the number of entries in directory table is fixed to 16, why have a field state it out loud? Can't the loader just find out when parsing the entries? Well, the limit 16 is a soft limit, it exists because for now this works, if in future more need to be added, the "NumberOfRvaAndSizes" field value can be changed and the loader would not mind, provided OS knows what to do with those and the data they point to. Another reason this field exists is to accommodate for older programs compiled at a time when the max value was lower. But this does not mean you can alter this on your own, to add another entry you would also have to ensure windows knows what it should be used for and how? Unless you are on Windows Internal design team or present an idea to Microsoft which has real upsides and Microsoft goes for it or write your own loader, it would not work... unless of course you mod windows accordingly.

Additionally, all the entries exist in an ordered manner in all PE Files as per spec. This was done to make the loading logic simple and avoid the complexities of having to figure out which entries point to what kind of data and appear in Data directory array in what order.

Also, based on the type of data directory, the actual data they point to may appear to be in a specific section or at the start of that section but assuming so may be a mistake.

| Offset (PE/PE32+) | Field | Description |
| --- | --- | --- |
| 96/112 | Export Table | A structure (IMAGE\_EXPORT\_DIRECTORY) that lists the functions and data that this binary makes available (exports) to other modules. This is the core component of a DLL and points to the **.edata** section. |
| 104/120 | Import Table | An array of structures (IMAGE\_IMPORT\_DESCRIPTOR) that lists all the DLLs the binary depends on and the functions it imports from them. The loader uses this to resolve dependencies. This points to the **.idata** section. |
| 112/128 | Resource Table | The root of a tree-like structure (IMAGE\_RESOURCE\_DIRECTORY) that organizes the binary's embedded resources, such as icons, images, version information, and string tables. This points to the **.rsrc** section. |
| 120/136 | Exception Table | An array of structures (IMAGE\_RUNTIME\_FUNCTION\_ENTRY for x64) that provides the necessary information for the system to handle exceptions and unwind the stack. This is critical for 64-bit applications and points to the **.pdata** section. |
| 128/144 | Certificate Table | The file offset (not an RVA) to the Authenticode digital signatures of the file. Certificates are appended after checksum calculations and so exist outside the image mapped region. |
| 136/152 | Base Relocation Table | A series of blocks that list all the locations in the code and data that contain absolute addresses. The loader uses this table to patch these addresses if the file cannot be loaded at its preferred ImageBase. This points to the **.reloc** section. |
| 144/160 | Debug | An array of structures (IMAGE\_DEBUG\_DIRECTORY) that contain debugging information. Most commonly, it holds a reference to an external Program Database (.pdb) file, including its path and GUID. |
| 152/168 | Architecture | Reserved for architecture-specific data. Its usage varies, but it is often zero. On some platforms, it has been used for things like a Global Pointer register description. |
| 160/176 | Global Ptr | The RVA of the global pointer value, used as a base for accessing global variables in certain architectures like MIPS and Alpha AXP to optimize access. It is typically zero on x86/x64. |
| 168/184 | TLS Table | A structure (IMAGE\_TLS\_DIRECTORY) that provides information for creating per-thread unique data. It includes pointers to TLS initialization callbacks that run before the main entry point. This points to the **.tls** section. |
| 176/192 | Load Config Table | A structure (IMAGE\_LOAD\_CONFIG\_DIRECTORY) that contains various configuration details, many of which are related to modern security features like Control Flow Guard (CFG) and overriding the default SEH handler. |
| 184/200 | Bound Import | A table used for "bound imports," an optimization where the expected addresses of imported functions are pre-calculated and stored in the executable. If the target DLL is loaded at a different address, the loader falls back to the standard Import Table. |
| 192/208 | IAT | A table of function pointers that is filled in by the loader with the actual memory addresses of the imported functions. The program's code uses this table to call external functions. The IAT is often part of the **.idata** section. |
| 200/216 | Delay Import Descriptor | A table for DLLs that are to be loaded on-demand (the first time a function from that DLL is called) rather than at process startup. This can improve an application's initial load time. |
| 208/224 | CLR Runtime Header | A pointer to data related to .NET executables. It contains information for the Common Language Runtime (CLR), such as metadata and entry point details for managed code. |
| 216/232 | Reserved, must be zero | This directory is reserved and must be zero. |

Looking at the data directory portion of our executable we can see only 5 actually point to something and the rest, as discussed above, have their RVA and Size values set to zero.

![](images/art_headers_pe_header_optional_data_dirs.png)

Let us break these down, in order, only mentioning the ones that actually point to something:

- Import Table: RVA: 0x2334 Size: 0x28 (40 Bytes)

- Resource Table: RVA: 0x5000 Size: 0x1E0 (480 Bytes)

- Exception Table: RVA: 0x3000 Size: 0x18 (24 Bytes)

- Debug Directory: RVA: 0x210C Size: 0x54 (84 Bytes)

- Import Address Table: RVA: 0x2000 Size: 0x40 (64 Bytes)

## Section Table

Immediately after PE Optional Header exists the Section table. Since no previous headers contain a pointer to this table, the only way for the loader to get to this is by going through the optional header till the end and then assuming (as per spec) that next "PE File Header' NumberOfSections" \* "Size of a single section table entry" Bytes belong to the section table.

Each entry has a size of 40Bytes with the following fields:

| Offset | Size | Field | Description |
| --- | --- | --- | --- |
| 0 | 8 | Name | An 8-byte, null-padded UTF-8 encoded string. If the string is exactly 8 characters long, there is no terminating null. For longer names, this field contains a slash (/) that is followed by an ASCII representation of a decimal number that is an offset into the string table. Executable images do not use a string table and do not support section names longer than 8 characters. |
| 8 | 4 | VirtualSize | The total size of the section when loaded into memory. |
| 12 | 4 | VirtualAddress | For executable images, the RVA for the first byte of the section. |
| 16 | 4 | SizeOfRawData | The size of the section on disk.   \- For executable images, this must be a multiple of FileAlignment from the optional header.   \- If this is less than VirtualSize, the remainder of the section is zero-filled. Because the SizeOfRawData field is rounded but the VirtualSize field is not, it is possible for SizeOfRawData to be greater than VirtualSize as well. When a section contains only uninitialized data, this field should be zero. |
| 20 | 4 | PointerToRawData | The file pointer to the first page of the section within the COFF file. For executable images, this must be a multiple of FileAlignment from the optional header. For object files, the value should be aligned on a 4-byte boundary for best performance. When a section contains only uninitialized data, this field should be zero. |
| 24 | 4 | PointerToRelocations | The file pointer to the beginning of relocation entries for the section. This is set to zero for executable images or if there are no relocations. |
| 28 | 4 | PointerToLinenumbers | The file pointer to the beginning of line-number entries for the section. This is set to zero if there are no COFF line numbers. This value should be zero for an image because COFF debugging information is deprecated. |
| 32 | 2 | NumberOfRelocations | The number of relocation entries for the section. This is set to zero for executable images. |
| 34 | 2 | NumberOfLinenumbers | The number of line-number entries for the section. This value should be zero for an image because COFF debugging information is deprecated. |
| 36 | 4 | Characteristics | The flags that describe the characteristics of the section. |

Section Characteristic Flags >

| Flag | Value | Description |
| --- | --- | --- |
|  | 0x00000000 | Reserved for future use. |
|  | 0x00000001 | Reserved for future use. |
|  | 0x00000002 | Reserved for future use. |
|  | 0x00000004 | Reserved for future use. |
| IMAGE\_SCN\_TYPE\_NO\_PAD | 0x00000008 | The section should not be padded to the next boundary. This flag is obsolete and is replaced by IMAGE\_SCN\_ALIGN\_1BYTES. This is valid only for object files. |
|  | 0x00000010 | Reserved for future use. |
| IMAGE\_SCN\_CNT\_CODE | 0x00000020 | The section contains executable code. |
| IMAGE\_SCN\_CNT\_INITIALIZED\_DATA | 0x00000040 | The section contains initialized data. |
| IMAGE\_SCN\_CNT\_UNINITIALIZED\_ DATA | 0x00000080 | The section contains uninitialized data. |
| IMAGE\_SCN\_LNK\_OTHER | 0x00000100 | Reserved for future use. |
| IMAGE\_SCN\_LNK\_INFO | 0x00000200 | The section contains comments or other information. The .drectve section has this type. This is valid for object files only. |
|  | 0x00000400 | Reserved for future use. |
| IMAGE\_SCN\_LNK\_REMOVE | 0x00000800 | The section will not become part of the image. This is valid only for object files. |
| IMAGE\_SCN\_LNK\_COMDAT | 0x00001000 | The section contains COMDAT data. This is valid only for object files. |
| IMAGE\_SCN\_GPREL | 0x00008000 | The section contains data referenced through the global pointer (GP). |
| IMAGE\_SCN\_MEM\_PURGEABLE | 0x00020000 | Reserved for future use. |
| IMAGE\_SCN\_MEM\_16BIT | 0x00020000 | Reserved for future use. |
| IMAGE\_SCN\_MEM\_LOCKED | 0x00040000 | Reserved for future use. |
| IMAGE\_SCN\_MEM\_PRELOAD | 0x00080000 | Reserved for future use. |
| IMAGE\_SCN\_ALIGN\_1BYTES | 0x00100000 | Align data on a 1-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_2BYTES | 0x00200000 | Align data on a 2-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_4BYTES | 0x00300000 | Align data on a 4-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_8BYTES | 0x00400000 | Align data on an 8-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_16BYTES | 0x00500000 | Align data on a 16-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_32BYTES | 0x00600000 | Align data on a 32-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_64BYTES | 0x00700000 | Align data on a 64-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_128BYTES | 0x00800000 | Align data on a 128-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_256BYTES | 0x00900000 | Align data on a 256-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_512BYTES | 0x00A00000 | Align data on a 512-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_1024BYTES | 0x00B00000 | Align data on a 1024-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_2048BYTES | 0x00C00000 | Align data on a 2048-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_4096BYTES | 0x00D00000 | Align data on a 4096-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_ALIGN\_8192BYTES | 0x00E00000 | Align data on an 8192-byte boundary. Valid only for object files. |
| IMAGE\_SCN\_LNK\_NRELOC\_OVFL | 0x01000000 | The section contains extended relocations. |
| IMAGE\_SCN\_MEM\_DISCARDABLE | 0x02000000 | The section can be discarded as needed. |
| IMAGE\_SCN\_MEM\_NOT\_CACHED | 0x04000000 | The section cannot be cached. |
| IMAGE\_SCN\_MEM\_NOT\_PAGED | 0x08000000 | The section is not pageable. |
| IMAGE\_SCN\_MEM\_SHARED | 0x10000000 | The section can be shared in memory. |
| IMAGE\_SCN\_MEM\_EXECUTE | 0x20000000 | The section can be executed as code. |
| IMAGE\_SCN\_MEM\_READ | 0x40000000 | The section can be read. |
| IMAGE\_SCN\_MEM\_WRITE | 0x80000000 | The section can be written to. |

Let us now look at the Section Table/Header in our executable:

![](images/art_headers_section.png)

Total 5, divided by different colors (at least that was the intention).

1. Name: ".text"
    - VirtualSize: 0x13B (315 Bytes)
    
    - VirtualAddress: 0x1000 (RVA)
    
    - SizeOfRawData: 0x200 (512 Bytes)
    
    - PointerToRawData: 0x400 (File Offset)
    
    - PointerToRelocations: 0 (For Executables)
    
    - PointerToLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - NumberOfRelocations: 0 (For Executables)
    
    - NumberOfLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - Characteristics: 0x60000020, Corresponds to:
        - IMAGE\_SCN\_MEM\_READ (0x40000000)
        
        - IMAGE\_SCN\_MEM\_EXECUTE (0x20000000)
        
        - IMAGE\_SCN\_CNT\_CODE (0x20)

3. Name: ".rdata"
    - VirtualSize: 0x418 (1048 Bytes)
    
    - VirtualAddress: 0x2000 (RVA)
    
    - SizeOfRawData: 0x600 (1536 Bytes)
    
    - PointerToRawData: 0x600 (File Offset)
    
    - PointerToRelocations: 0 (For Executables)
    
    - PointerToLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - NumberOfRelocations: 0 (For Executables)
    
    - NumberOfLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - Characteristics: 0x40000040, Corresponds to:
        - IMAGE\_SCN\_MEM\_READ (0x40000000)
        
        - IMAGE\_SCN\_CNT\_INITIALIZED\_DATA (0x40)

5. Name: ".pdata"
    - VirtualSize: 0x18 (24 Bytes)
    
    - VirtualAddress: 0x3000 (RVA)
    
    - SizeOfRawData: 0x200 (512 Bytes)
    
    - PointerToRawData: 0xC00 (File Offset)
    
    - PointerToRelocations: 0 (For Executables)
    
    - PointerToLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - NumberOfRelocations: 0 (For Executables)
    
    - NumberOfLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - Characteristics: 0x40000040, Corresponds to:
        - IMAGE\_SCN\_MEM\_READ (0x40000000)
        
        - IMAGE\_SCN\_CNT\_INITIALIZED\_DATA (0x40)

7. Name: ".msvcjmc" (MSVC [Just My Code](https://learn.microsoft.com/en-us/cpp/build/reference/jmc?view=msvc-170), This section exists because the executable is a debug version and while most debug data is in a separate file, this contains a list of entries with format: Function RVA, Function Size, Flags, File or Module Identifier. If you find this in a malware, it would tell you which functions were written by user and are not part of 3rd party, system or internal libraries. While this comes up as a section, windows loader does not give a flying "segmentation fault" about it! It will map it into memory and that is about it.)
    - VirtualSize: 0xA0 (160 Bytes)
    
    - VirtualAddress: 0x4000 (RVA)
    
    - SizeOfRawData: 0x200 (512 Bytes)
    
    - PointerToRawData: 0xE00 (File Offset)
    
    - PointerToRelocations: 0 (For Executables)
    
    - PointerToLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - NumberOfRelocations: 0 (For Executables)
    
    - NumberOfLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - Characteristics: 0xC0000040, Corresponds to:
        - IMAGE\_SCN\_MEM\_WRITE (0x80000000)
        
        - IMAGE\_SCN\_MEM\_READ (0x40000000)
        
        - IMAGE\_SCN\_CNT\_INITIALIZED\_DATA (0x40)

9. Name: ".rsrc"
    - VirtualSize: 0x1E0 (480 Bytes)
    
    - VirtualAddress: 0x5000 (RVA)
    
    - SizeOfRawData: 0x200 (512 Bytes)
    
    - PointerToRawData: 0x1000 (File Offset)
    
    - PointerToRelocations: 0 (For Executables)
    
    - PointerToLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - NumberOfRelocations: 0 (For Executables)
    
    - NumberOfLinenumbers: 0 (Part of COFF, No use in PE as debug info is stored separately)
    
    - Characteristics: 0x40000040, Corresponds to:
        - IMAGE\_SCN\_MEM\_READ (0x40000000)
        
        - IMAGE\_SCN\_CNT\_INITIALIZED\_DATA (0x40)

## In the Business of Imports!

Before we call it a day and leave headers, let us look at how imports are handled. We will be talking about imports mentioned in the import table and not the adhoc imports using LoadLibrary variants.

The windows loader is responsible (normally) of importing any DLLs mentioned in the Import table and resolving addresses to the desired functions. This requires the loader to refer to Import Table entries, Import Lookup Table entries and modify Import Address Table entries.

Before we look at the loader's role, let us understand the Import Table, Import Lookup Table and Import Address Table:

### Import Directory Table

This is the same Import Directory Table that we mentioned in data directories. It contains an array of Image\_Import\_Descriptor structures, one for each DLL and one additional structure (of the same type) that only contains zeroes to let the loader know "This is the End!" (Imagine Adelle's Voice as in "Skyfall") for the Import Directory Table.

Each Image\_Import\_Descriptor is structured as below:

1. OriginalFirstThunk: Size 4 Bytes: This contains the RVA to Import Lookup Table. It may be zero in case of Bound Imports but let us leave that aside for a moment.

3. TimeDateStamp: Size 4 Bytes: In case of unbound imports (i.e. what we are focusing at) this will be 0 and will be updated to the time and date value of when the DLL was loaded. In case of bound imports this will stay -1 and actual time and date appear in Bound Imports Table.

5. ForwarderChain: Size 4 Bytes: Index of the first forwarder chain reference. A dll may forward API calls made to it, to another DLL.

7. Name: An RVA to an ASCII String naming the DLL this import descriptor entry corresponds to.

9. FirstThunk: An RVA to the Import Address Table.

### Import Lookup Table

Also known as Import Name Table, it tells the loader which functions are required from the DLL and if it should use ordinals or name to find that function and resolve its address.

The size of entries in ILT varies depending on architecture (32Bit for x86 and 64 Bit for x64) and similar to the situation in Import Directory Table, the last entry in ILT is also zeroed out to let the loader know, its over.

If the Most Significant Bit of the ILT entry is set (i.e. 1) then it indicates to loader that the function should be searched using ordinal. The remaining bits in this case represent the value of ordinal.

![](images/art_headers_import_ilt-1.png)

If the MSB of the ILT entry is not set (i.e. 0) then it indicates to loader that it needs to use the function name to search the function in the associated DLL. The remaining bits in this case represent the RVA to another structure known as IMAGE\_IMPORT\_BY\_NAME structure which contains the referred to as hint (4 Bytes) and a Null terminated ASCII Function Name.

1. Hint: Size 4 Bytes: Expected index value of the function in targeted DLLs export table as per the linker. This may or may not be accurate but that does not matter. It was introduced for optimisation during the old HDD days.

3. Name: Size Variable: An ASCII Null Terminated Function Name string. This should be accurate or the loader will abort the entire loading process.

Not sure but this may be windows loader declaring a war against Shakespeare... "What's in the Name, you say? That rose may smell the same but good luck running your executables."

### Import Address Table

This is an interesting Table, while on disk the structure and contents of IAT is identical to that of ILT.

![](images/art_headers_import_iat.png)

As soon as the image gets loaded and the imports are resolved, the loader overwrites the IAT contents with the current resolved address of the corresponding function.

### Tying the three together!

![](images/art_meme_three_together.png)

For succesfully importing required functions, the loader has to deal with all the three and below is how it does it:

1. From the data directory part of Optional header the loader finds the RVA to the Import Table.

3. As discussed, the import table has one Import Descriptor entry per DLL that needs to be loaded.

5. So for each Import Descriptor entry, the loader checks the name of the DLL and loads it into the process virtual memory space.

7. It then looks at the OriginalFirstThunk RVA, this takes it to the corresponding ILT, a table containing the list of functions it needs to resolve addresses to from that specific DLL.

9. For each entry in the ILT, it first checks if the MSB is 1 or 0.
    - If it is 1, then the loader knows it has to look for the function using the ordinal number (represented by rest of the bits of the ILT entry.) in the targeted DLLs export table.
    
    - If it is 0, then the loader uses the rest of the bits as an RVA to a table containing the Index Hint and the actual Function Name.
        - If the export table index given by hint does not have a function with same name as defined by the function name field, the loader will just start searching the export table using the name.

11. Once the function is found (irrespective of how) the loader takes the address at which the function resides and using the FirstThunk RVA (Which Points to associated IAT) it overwrites the contents of the IAT entry associated with the function with the current address of the function in the virtual address space.

13. This process repeats until all imports are resolved. If not, then the loader aborts the entire loading process and the executable does not work. You may be familiar with "steam-api.dll not found" errors.

This was loader resolving imports but how do functions get called and executed when the code is being executed? Here is where the linker's magic comes into picture, from the execution standpoint the CPU has no idea of a function just based on the name, it deals with addresses and actual code. So the linker has to do something special:

1. When the executable code needs to run a function from an imported DLL you would see something like: "CALL qword ptr \[->KERNEL32.DLL::GetStdHandle\]" (this is from Ghidra).

3. This pointer would have to be decided during compile/linking time. But since there is no gurantee DLLs would be loaded where the executable wants, there is no way to ascertain at compile time what the actual address of the function will be.

5. This is where the linker plays a game. Instead of giving the address of actuall function (which it anyways does not know for every runtime) it puts the address of the IAT associated with the function.

7. Here, "KERNEL32.DLL::GetStdHandle" refers to the IAT associated with "GetStdHandle" and the square brackets basically de-reference and provides the "CALL qword ptr " with the address placed in IAT i.e. the actual address of the function placed there by loader. (Obviously not when the executable is not loaded in memory.)

![](images/art_import_runtime_call.png)

As always, let us look at our little executable, which only imports functions from Kernel32.dll and to keep it short, we will limit ourselves to a single function "WriteConsoleW".

We start with the Import Directory Table address we identified in the Data Directory section i.e. "0x2334". Converting it to file offset

(Offset = File Offset of the start of Section (from section header) + ( Table RVA from Optional Header - Section Start RVA))

We get "0x934", below is the output of Hex Editor showing the Import Directory Table, looking at the OFT value (OriginalFirstThunk or the RVA to ILT) we see it to be 0x2360. The FT value (RVA to IAT) is "0x2000", for now it has no use as the IAT is same as ILT on disk. Following the entry is the all zero padding to let loader know, it's over.

![](images/art_import_file_importdescriptor.png)

In our case, OFT becomes:

File Offset = 0x600 + (0x2360 - 0x2000) = 0x960

Looking at that file offset, we see 7 ILT entries and based on all of them having MSB as 0 you can tell these are all Import By Name, so there has to be a Hint/Name Table as well. The last one is all zero to let loader know the ILT is over.

![](images/art_import_file_ilt.png)

The "WriteConsoleW" is the one with ILT entry as "0x23FA", which is an RVA to its Name/Hint Table and in terms of File Offset, It calculates to "0x9FA". From this address we take 4 Bytes for the hint ("0x65E" here) and after that keep on considering everything until we hit a Null ("0x00"). As you can see, we have the Hint and the Name.

![](images/art_import_file_writeconsolew_namehinttable.png)

Below is the IAT (File offset 0x600) in file, you can see it is identical to ILT.

![](images/art_import_file_iat.png)

To have a meaningfull look at IAT, let us load the executable in x64dbg and stop at Entry Point. Since the RVA for IAT is "0x2000", it will be at the start of the ".rdata"section. Let us follow the section's memory space in dump. x64dbg has kindly pre-highlighted the portion of interest with red underline. These are resolved function addresses for the 7 functions needed from Kernel32.dll.

![](images/art_import_runtime_iat.png)

Below are the contents at the address corresponding to WriteConsoleW i.e. "0x7ff84f3d0eb0". But what is this? A single jump and then interrupts? Well this is not full implementation, since Windows 7, implementations of most functions have been shifted to kernelbase.dll (hence that too is loaded) and Kernel32.dll acts just as a forwarder, there for compatibility reasons. In the image you see a jump to the WriteConsoleW implementation in kernelbase.dll

![](images/art_import_runtime_writeconsolew_call_k32.png)

## The Complete Picture?

Now is the time to put all of this together and attempt to create a hypothetical memory map for the sample executable based on everything that we know. Obviously, we will need to assume some things:

1. ImageBase: 0x140000000 (Let us give this exe what it desires, at least in this hypothetical world)

3. kernel32.dll Base address: 0x7FFD17D00000 (This is the only DLL my executable uses APIs from, however, almost all of the API calls to kernel32.dll are forwarded to kernelbase.dll where the actual implementation resides, this implementation further depends on ntdll.dll for performing syscalls. Therefore both kernelbase.dll and ntdll.dll are loaded into process memory as well. For the memory map exercise, we will leave these out for simplicity.)

Now we can move forward. Let us first find out the memory map for sections. For this we need to keep in mind "SectionAlignment" value, in our case 0x1000. If a section is of size 0x2500 then the memory region alloted to it should be a multiple of section alignment in size and obviously greater than the size of the section i.e. in our example a virtual address space of size 0x3000 and will have 0xB00 Bytes (or 2816 Bytes) worth of padding with zeroes.

Based on the data at hand and assumptions, we can map the exe into memory in the below layout:

**Virtual Addr: 0x140000000 -> Image Base & Start of the MZ Header.**

Permissions: Read

\------ All Headers (0x400 or 1024 Bytes) ------

\------ Padding of 3072 Bytes ------

**Virtual Addr: 0x140001000 -> ImageBase + BaseOfCode -> Start of .text Section.**

Permissions: Read & Execute

Entry Point: 0x140001080

\------ All Code (0x13B or 315 Bytes) ------

\------ Padding of 3781 Bytes ------

**Virtual Addr: 0x140002000 -> ImageBase + RVA of .rdata -> Start of .rdata Section.**

Permissions: Read

\------ IAT from 0x140002000 to 0x140002040 ------

\------ Other Data (0x3D8 or 984 Bytes) ------

\------ Padding of 3048 Bytes ------

**Virtual Addr: 0x140003000 -> ImageBase + RVA of .pdata -> Start of .pdata Section.**

Permissions: Read

\------ All Exception and stack unwinding info (24 Bytes) ------

\------ Padding of 4072 Bytes ------

**Virtual Addr: 0x140004000 -> ImageBase + RVA of .msvcjmc -> Start of .msvcjmc Section.**

Permissions: Read, Write & Copy-on-Write

\------ All Just My Code Data (160 Bytes) ------

\------ Padding of 3936 Bytes ------

**Virtual Addr: 0x140005000 -> ImageBase + RVA of .rsrc -> Start of .rsrc Section.**

Permissions: Read

\------ All Resources (480 Bytes) ------

\------ Padding of 3616 Bytes ------

\------ End of Image ------

^

|

|

|

Other Things or Nothing

|

|

|

v

**Virtual Addr: 0x7FF84F3B0000 -> Kernel32.dll Image Base.**

/|\\

Kernel32.dll's Contents

\\|/

End of Kernel32.dll

## The End!

While I have tried to put as much as possible in this article, it still does not do complete justice to the PE format, there are more details and nuances that can be added, but the objective here was to provide enough for a malware analyst and not rewrite the PE Spec. As always, all feedback is welcome and "This program cannot be run in DOS mode."
