# Custom x86-64 Static ELF Linker

*Source code is private per Columbia University policy. This document outlines the system design and core implementation details.*

## Overview
This project implements a custom static linker designed for 64-bit x86 Executable and Linkable Format (ELF) binaries. The system acts as a specialized compilation pipeline stage, ingesting multiple relocatable object files (`.o`), resolving symbols and memory addresses across them, and outputting a fully assembled, statically linked executable (`a.out`). 

Built entirely from scratch, the linker handles the complex minutiae of the ELF specification, including section parsing, virtual memory layout planning, string table concatenation, and PC-relative instruction patching.

## System Architecture & Linking Pipeline

The architecture of the linker is structured around a multi-pass pipeline to ensure all symbols and offsets are fully resolved before the final binary generation.

### Phase 1: Ingestion and ELF Parsing
The lifecycle begins by mapping all input object files into memory for efficient processing.
* **Memory Mapping:** Files are mapped directly into the process's virtual address space, eliminating the need for iterative standard I/O reads.
* **Validation:** The system parses the ELF Header (`Elf64_Ehdr`), strictly validating the ELF magic numbers and ensuring the file type is a valid relocatable object (`ET_REL`).
* **Section Indexing:** The system traverses the Section Header Table to locate and index pointers for critical sections within each object file:
  * `.text` (executable instructions)
  * `.symtab` (symbol definitions)
  * `.strtab` (symbol string names)
  * `.rela.text` (relocation entries for the text section)

### Phase 2: Global Layout & Symbol Table Merging
Because the final executable requires a unified virtual memory space, the linker must calculate where every object file's code will reside.
* **Text Segment Concatenation:** The linker calculates the cumulative size of all `.text` sections to determine the layout of the final output file. Each object file is assigned an absolute offset relative to the base of the final executable's code segment.
* **Symbol Resolution:** The system iterates through the symbol tables of all ingested files to build a master symbol table.
  * Local and undefined symbols are filtered out.
  * Global symbols are assigned their definitive virtual addresses by adding the object's computed text offset to the base virtual address (hardcoded to `0x401000`).
  * The system actively monitors for symbol collisions, aborting if duplicate global symbols are found.
* **Entry Point Detection:** During this pass, the system specifically hunts for the `_start` symbol to define the ultimate entry point of the executable.

### Phase 3: Relocation and Instruction Patching
With all global symbols mapped to definitive virtual addresses, the system resolves inter-object dependencies.
* **Relocation Table Parsing:** The system evaluates the `.rela.text` section of each object file, mapping relocation targets to the master symbol table.
* **Offset Calculation:** The linker supports standard 32-bit PC-relative relocations (`R_X86_64_PC32` and `R_X86_64_PLT32`). It calculates the precise runtime distance between the instruction making the reference and the target symbol using the standard formula: `Symbol Address - Reference Address + Addend`.
* **In-Memory Patching:** The computed offsets are directly patched into the mapped `.text` sections in memory, preparing them for final writing.

### Phase 4: Binary Emission and Structuring
The final phase involves constructing the new `ET_EXEC` ELF file from the patched data and generated tables.
* **Header Generation:** A new 64-bit ELF header is constructed, defining the target machine architecture (`EM_X86_64`) and the calculated `_start` entry point.
* **Program Headers (Segments):** The system generates a Program Header Table defining two primary memory segments for the OS loader:
  * **Segment 0:** Read-only (`PF_R`), containing the ELF and Program headers.
  * **Segment 1:** Read and Execute (`PF_R | PF_X`), containing the concatenated `.text` payload.
* **Section Headers:** A finalized Section Header Table is built to structure the `.text`, `.symtab`, `.strtab`, and `.shstrtab` (Section Header String Table) sections for debugging and analysis tools (like `readelf` or `objdump`).
* **Page-Aligned Writing:** The system writes the headers and sections to the output file, meticulously padding byte structures with zeroes to ensure strict `0x1000` (4KB) page alignment, satisfying standard OS memory management requirements.

## Target Virtual Memory Map

The linker is designed to produce executables with a deterministic memory layout upon execution:

| Virtual Address | Segment | Contents | Permissions |
| :--- | :--- | :--- | :--- |
| `0x400000` | `PT_LOAD` (0) | ELF Header & Program Header Table | Read |
| `0x401000` | `PT_LOAD` (1) | Merged `.text` sections (Executable Code) | Read / Execute |
| Variable | N/A (Non-Loadable) | Symbol Tables & String Tables | None |

## Key Technical Constraints & Design Decisions
* **Statically Allocated Buffers:** To reduce runtime overhead, certain structures (like the merged symbol table) rely on predefined memory allocations, optimized for standard academic and small-to-medium project workloads.
* **Relocation Scope:** The architecture intentionally focuses on position-dependent executable generation, exclusively handling 32-bit PC-relative data references, bypassing the need for complex Position Independent Code (PIC) features like the Global Offset Table (GOT).
* **Zero-Dependency Goal:** The output executable relies purely on the OS system call interface rather than external dynamically linked libraries (like `libc`), making it a true static binary.
