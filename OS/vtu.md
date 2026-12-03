# Operating Systems — Complete Notes
> Basic to Advanced | VTU CSE | 1BCS304 (2025 Scheme) | GitHub Study Reference

> **VTU 2025 Scheme note:** This is a comprehensive OS concept reference aligned to course **1BCS304**. The official scheme confirms the course code, semester and assessment structure, but the scheme table alone does not establish the detailed module-wise syllabus. Use the latest official course-content document/college handout for exact module mapping and exam coverage.

## About these notes

These notes are designed as a structured learning reference for Operating Systems (OS), from fundamentals to advanced concepts. This reference is aligned to B.E. Computer Science and Engineering, VTU 2025 Scheme: **1BCS304 — Operating Systems**, III Semester, PCC, 3 credits, 3 lecture hours per week, 50 CIE + 50 SEE marks. The official scheme confirms the course and assessment structure. Exact module-wise mapping must be checked against the latest official course-content document or college handout; do not assume older 2022-scheme module divisions are identical. Additional topics are included to build practical systems knowledge.

**How to study:** Read the fundamentals first, follow the VTU modules in order, solve the numerical problems by hand, implement algorithms in C, and then study the advanced sections.

---

# Contents

1. [Operating Systems Fundamentals](#1-operating-systems-fundamentals)
2. [OS Classification](#2-os-classification)
3. [Computer-System Organization](#3-computer-system-organization)
4. [OS Services and System Structures](#4-os-services-and-system-structures)
5. [Core OS Concepts — System Structures](#5-vtu-module-1--introduction-and-system-structures)
6. [Process Management and File Systems](#6-vtu-module-2--process-management-and-file-systems)
7. [Memory Management](#7-vtu-module-3--memory-management)
8. [Deadlocks](#8-vtu-module-4--deadlocks)
9. [Security and Protection](#9-vtu-module-5--security-and-protection)
10. [Beyond the Core — Advanced Operating Systems](#10-beyond-vtu--advanced-operating-systems)
11. [Linux and Practical OS Commands](#11-linux-and-practical-os-commands)
12. [Important Comparisons](#12-important-comparisons)
13. [Numerical Problem Formula Sheet](#13-numerical-problem-formula-sheet)
14. [Practice Questions](#14-practice-questions)
15. [Glossary](#15-glossary)
16. [References](#16-references)

---

# 1. Operating Systems Fundamentals

## 1.1 What is an Operating System?

An **Operating System (OS)** is system software that manages computer hardware and software resources and provides services to application programs.

It acts as an intermediary between users/applications and the computer hardware.

```text
+-----------------------------+
|            USER             |
+-----------------------------+
              |
+-----------------------------+
|     APPLICATION PROGRAMS    |
| Browser | Editor | Games    |
+-----------------------------+
              |
+-----------------------------+
|       OPERATING SYSTEM      |
| Process | Memory | Files    |
| I/O | Security | Networking |
+-----------------------------+
              |
+-----------------------------+
|           HARDWARE          |
| CPU | RAM | Disk | Devices  |
+-----------------------------+
```

Examples: Microsoft Windows, GNU/Linux, macOS, Android, iOS and Unix.

## 1.2 Main objectives of an OS

1. **Convenience:** Makes a computer easier to use.
2. **Efficiency:** Uses CPU, memory and devices effectively.
3. **Resource management:** Allocates resources among competing programs.
4. **Abstraction:** Hides hardware complexity behind simpler interfaces.
5. **Protection:** Prevents unauthorized access and interference.
6. **Reliability:** Detects errors and supports recovery.
7. **Ability to evolve:** Supports new hardware and features.

## 1.3 Main functions of an OS

- Process and thread management
- CPU scheduling
- Main-memory management
- Virtual-memory management
- File-system management
- Secondary-storage management
- I/O and device management
- Networking and communication
- Protection and security
- Error detection and accounting
- User interface and system-call interface

## 1.4 OS as a resource manager

The OS manages:
- CPU time
- Main memory
- Storage space
- I/O devices
- Files and directories
- Network resources

It decides **which process receives which resource, when, and for how long**.

## 1.5 Kernel and shell

**Kernel:** The central component of an OS. It runs with privileged access and manages core services such as scheduling, memory, devices and system calls.

**Shell:** A user interface that accepts commands and starts programs. A shell may be command-line based (Bash) or graphical.

The shell is not the kernel. A computer can use different shells with the same kernel.

## 1.6 User mode and kernel mode

Modern processors provide execution modes to protect the system.

| User mode | Kernel mode |
|---|---|
| Runs ordinary applications | Runs privileged OS code |
| Restricted instructions and access | Privileged instructions permitted |
| Cannot directly access protected kernel memory | Can access kernel-managed resources |
| Failure is usually isolated to the process | A kernel failure can affect the whole system |

A **mode bit** or equivalent processor state identifies the current execution privilege.

A program requests an OS service using a system call. The CPU switches to kernel mode, the kernel performs the operation, and execution eventually returns to user mode.

## 1.7 Interrupts, traps and exceptions

- **Interrupt:** Usually an asynchronous event, commonly generated by hardware.
- **Exception:** A synchronous event caused by the current instruction, such as division by zero or a page fault.
- **Trap:** Often refers to a deliberate synchronous transfer to the kernel, such as a system call; terminology varies by architecture.

The OS saves the required execution state, runs the appropriate handler, and resumes or terminates the interrupted activity.

## 1.8 Booting process

A simplified boot sequence:

1. Power is applied and firmware (BIOS/UEFI) initializes hardware.
2. Firmware selects a boot device.
3. A bootloader is loaded.
4. The bootloader loads the kernel and, where needed, an initial RAM filesystem.
5. The kernel initializes memory management, devices and core subsystems.
6. The first user-space process or service manager starts.
7. System services and the login/user interface become available.

**Cold boot:** Starting from a powered-off state.  
**Warm boot:** Restarting without fully removing power.

---

# 2. OS Classification

Operating systems can be classified by how they execute work, respond to events, and organize resources.

## 2.1 Batch operating system

Jobs are collected and processed in batches, usually with little or no interaction while a job executes.

**Advantages:** Efficient for repetitive large workloads; reduces manual setup between similar jobs.  
**Disadvantages:** Long turnaround time; difficult interactive debugging; a job may wait a long time.

Example: Traditional offline payroll processing.

## 2.2 Multiprogramming operating system

Several programs are kept in memory. When one program waits for I/O, the CPU can execute another.

**Goal:** Improve CPU utilization.

Multiprogramming does not necessarily mean that multiple programs execute at the exact same instant on one CPU core.

## 2.3 Time-sharing / multitasking operating system

CPU time is divided into small intervals called **time slices** or **quanta**. The CPU rapidly switches among runnable processes to provide interactive response.

**Advantages:** Good interactive response and resource sharing.  
**Challenges:** Context-switch overhead, scheduling complexity and security isolation.

## 2.4 Multiprocessing operating system

Uses two or more processing units/CPU cores.

- **SMP (Symmetric Multiprocessing):** Processors are peers and typically share main memory and OS responsibilities.
- **AMP (Asymmetric Multiprocessing):** Processors may have assigned or unequal roles.

Benefits include parallel execution, throughput and potential fault resilience.

## 2.5 Real-time operating system (RTOS)

A real-time system must produce a response within a specified timing constraint.

- **Hard real-time:** Missing a deadline is considered system failure.
- **Firm real-time:** A late result has no value, although occasional misses may be tolerated.
- **Soft real-time:** Late results are undesirable but may still be useful.

Examples of application areas: industrial control, avionics, robotics and medical equipment. Not every real-time system is necessarily faster than a general-purpose system; predictability is the key property.

## 2.6 Distributed operating system

Coordinates multiple networked computers and may present resources as a unified system.

Important concerns:
- Communication latency
- Naming and resource discovery
- Synchronization
- Replication
- Fault tolerance
- Distributed consistency

## 2.7 Network operating system

Provides network services such as remote login, file sharing, printing and centralized administration. Users may remain aware that resources are on separate machines.

## 2.8 Embedded operating system

Designed for a dedicated device or constrained environment, often with limited memory, power or processing capacity.

Examples: routers, appliances, controllers and IoT devices.

## 2.9 Mobile operating system

Designed for mobile hardware, touch interfaces, battery constraints, sensors, wireless connectivity and application sandboxing.

Examples: Android and iOS.

## 2.10 Virtual-machine operating system environment

A hypervisor creates virtual hardware environments in which multiple guest operating systems can run on one physical host.

## 2.11 Classification summary

| Type | Main idea | Typical use |
|---|---|---|
| Batch | Jobs processed in groups | Payroll |
| Multiprogramming | Keep CPU busy while jobs wait | General computing |
| Time-sharing | Interactive CPU time slices | Multi-user systems |
| Multiprocessing | Multiple CPUs/cores | Servers and desktops |
| Real-time | Predictable deadline response | Control systems |
| Distributed | Coordinated networked machines | Distributed services |
| Network OS | Network resource services | File/print servers |
| Embedded | Dedicated constrained device | Appliances |
| Mobile | Phone/tablet environment | Smartphones |

---

# 3. Computer-System Organization

## 3.1 Basic computer-system components

- **CPU:** Executes instructions.
- **Main memory (RAM):** Holds currently active instructions and data.
- **Secondary storage:** Retains data without power.
- **I/O devices:** Keyboard, display, network adapter, sensors, etc.
- **Device controllers:** Control particular devices and expose registers/buffers.
- **System bus/interconnect:** Connects system components.

## 3.2 CPU and I/O operation

A process may execute instructions, request I/O, and wait for the device. The device controller performs the operation and signals completion, often through an interrupt.

## 3.3 Interrupt-driven I/O

1. A process requests I/O.
2. The OS/driver programs the device controller.
3. The process may block or other work may run.
4. The device completes the operation.
5. The controller raises an interrupt.
6. The interrupt handler processes completion.
7. The waiting process may become ready.

## 3.4 Direct Memory Access (DMA)

DMA allows a device controller to transfer blocks of data between a device and memory with limited CPU involvement.

The CPU configures the transfer; the DMA controller/device performs it; completion is typically reported using an interrupt.

**Benefit:** Reduces CPU overhead for large transfers.

## 3.5 Storage hierarchy

```text
Fastest, smallest, highest cost per bit
          CPU registers
               |
             Cache
               |
          Main memory
               |
          SSD / HDD
               |
       Optical / archive
Slowest, largest, lower cost per bit
```

The hierarchy balances speed, capacity, cost and persistence.

## 3.6 Caching

A cache stores copies of frequently or recently used data in a faster location.

- Cache hit: Requested data is present.
- Cache miss: Requested data is absent and must be fetched.
- Hit ratio = hits / total accesses.

Caches exist in hardware (CPU caches) and software/storage layers.

---

# 4. OS Services and System Structures

## 4.1 Operating-system services

1. User interface
2. Program execution
3. I/O operations
4. File-system manipulation
5. Communication
6. Error detection
7. Resource allocation
8. Accounting
9. Protection and security

## 4.2 System calls

A **system call** is the controlled interface through which a user program requests a service from the kernel.

Typical categories:

| Category | Purpose | Examples (Unix-like) |
|---|---|---|
| Process control | Create/execute/terminate processes | `fork`, `exec`, `wait`, `exit` |
| File management | Open/read/write/close files | `open`, `read`, `write`, `close` |
| Device management | Access device operations | `ioctl` |
| Information maintenance | Get process/system information | `getpid`, `uname` |
| Communication | Exchange data | `pipe`, `socket`, shared memory APIs |
| Protection | Manage permissions/identity | `chmod`, `setuid` |

The exact API and system-call names depend on the operating system.

## 4.3 API versus system call

An **API** is a programming interface used by application developers. A library function may call one or more system calls, or may complete entirely in user space.

Example: A C library function such as `printf()` formats output and may eventually use a lower-level write operation.

## 4.4 System programs

Utilities that provide a convenient environment for program development and execution:
- File tools
- Editors
- Compilers and assemblers
- Linkers and loaders
- Command interpreters
- System status tools
- Communication tools

## 4.5 OS design and implementation

Common design goals:
- Correctness
- Performance
- Reliability
- Security
- Portability
- Maintainability
- Scalability

Policy decides **what** should be done; mechanism determines **how** it is done. Separating policy and mechanism can improve flexibility.

## 4.6 OS structures

### Monolithic kernel
Many OS services execute in kernel space.

- Advantages: Efficient communication and low overhead in many paths.
- Disadvantages: Large trusted code base; faults can have broad impact.

### Layered structure
The OS is organized into layers, each using lower-level services.

- Advantages: Clear organization and easier reasoning.
- Disadvantages: Defining layers can be difficult; extra transitions may add overhead.

### Microkernel
Keeps a small set of essential functions in the kernel; other services may run as user-space servers.

- Advantages: Smaller kernel and stronger service isolation.
- Disadvantages: Communication/context-switch overhead can be significant.

### Modular kernel
Core kernel supports dynamically loadable modules, such as device drivers or file systems.

### Hybrid kernel
Combines ideas from multiple structures. Real-world labels differ and do not always describe a strict textbook architecture.

## 4.7 Virtual machines

A virtual machine (VM) is an isolated software environment that behaves like a computer.

- **Host:** Physical machine or host OS.
- **Guest:** OS running inside a VM.
- **Hypervisor/VMM:** Creates and manages VMs.

**Type 1 hypervisor:** Runs directly on hardware.  
**Type 2 hypervisor:** Runs as an application on a host OS.

Benefits: Isolation, consolidation, testing, portability and snapshots.  
Limitations: Resource overhead, device complexity and possible performance costs.

## 4.8 System boot and debugging

Bootstrapping loads the kernel and starts the system. OS debugging uses logs, tracing, crash dumps, performance counters and debuggers to diagnose failures and performance problems.

---

# 5. Core OS Concepts — System Structures

This section develops foundational OS concepts. It is not a claim about the official 2025 module numbering.

## 5.1 What an operating system does

Explain the OS from three perspectives:

- **User view:** Provides a convenient environment.
- **System view:** Allocates and controls hardware resources.
- **Implementation view:** A collection of kernel components, libraries, utilities and interfaces.

## 5.2 Computer-system organization and architecture

A computer system contains one or more CPUs, memory, device controllers and an interconnect. A controller manages a device or class of devices. CPUs and controllers can operate concurrently and coordinate through interrupts and shared memory.

### Multiprocessor architecture
- Increased throughput through parallel work.
- Shared-memory multiprocessors need synchronization.
- Cache coherence ensures processors do not indefinitely use inconsistent cached copies.

### Clustered systems
Multiple independent computers work together, often for high availability or high performance. Clusters may use shared or replicated storage.

## 5.3 Operating-system operations

- Interrupt-driven execution
- Dual-mode operation
- Timer protection
- Process management
- Memory management
- I/O management
- Storage management
- Protection and security

A timer prevents a process from retaining the CPU indefinitely: hardware can generate an interrupt after a configured interval.

## 5.4 Computing environments

- Traditional desktop/server computing
- Mobile computing
- Client-server computing
- Peer-to-peer computing
- Distributed computing
- Cloud computing
- Virtualized computing
- Embedded and real-time computing

## 5.5 Process concept — introduction

A process is a program in execution. It includes program code and its current execution state, memory, resources and OS-managed information.

A program is passive; a process is active.

## 5.6 Process states

Common five-state model:

```text
          admitted
   NEW ------------> READY
                       |
                    dispatch
                       v
                    RUNNING --------> TERMINATED
                       |                  exit
          I/O/event    |
          wait         v
                    WAITING
                       |
                 event completed
                       |
                       +-----------> READY

RUNNING -- preemption / time slice expired --> READY
```

- New: Being created.
- Ready: Waiting for CPU.
- Running: Currently executing.
- Waiting/Blocked: Waiting for an event or I/O.
- Terminated: Finished execution.

Some systems use additional suspended states.

## 5.7 Process Control Block (PCB)

The PCB is a kernel data structure containing information needed to manage a process.

Typical contents:
- Process identifier (PID)
- Process state
- Program counter
- CPU registers
- CPU scheduling information
- Memory-management information
- Accounting information
- I/O status and open-resource information

## 5.8 Context switch

A context switch saves the state of one process/thread and restores the state of another.

Steps:
1. An interrupt, trap, system call or scheduling event enters the kernel.
2. The current execution state is saved.
3. The scheduler chooses a runnable task.
4. The next task's state and address-space context are restored as required.
5. Execution resumes.

Context switching is overhead: it does not directly perform useful application work.

## 5.9 Process scheduling queues

- Job queue: Processes submitted to the system.
- Ready queue: Processes in memory ready to run.
- Device/wait queues: Processes waiting for I/O or events.

Schedulers:
- Long-term scheduler: Controls admission into the system.
- Short-term scheduler: Selects the next ready task for the CPU.
- Medium-term scheduler: May suspend and later resume processes.

## 5.10 Operations on processes

Common operations:
- Create process
- Execute program
- Wait for child/process
- Send signal/event
- Suspend/resume
- Terminate process

A parent-child process relationship may be represented as a process tree.

## 5.11 Interprocess communication (IPC)

Processes communicate using:

### Shared memory
Processes map a common memory region and exchange data directly.

- Fast after setup.
- Requires synchronization to prevent races.

### Message passing
Processes send and receive messages through OS-managed channels.

- Easier isolation and distributed use.
- May incur copying and communication overhead.

Other IPC mechanisms include pipes, named pipes, message queues, sockets, signals and remote procedure calls.

---

# 6. Process Management and File Systems

## Part A — Process management

## 6.1 Program versus process

| Program | Process |
|---|---|
| Passive set of instructions | Active execution |
| Stored as a file | Has runtime state |
| Does not itself need a PCB | Managed using a PCB |
| One program can create many processes | Each process is an execution instance |

## 6.2 Implementing processes

The OS represents each process using a PCB and associated kernel data structures. The process address space commonly includes code, data, heap and stack.

```text
High addresses
+------------------+
| Stack            | grows down (typical)
+------------------+
| Memory-mapped    |
| regions/libraries|
+------------------+
| Heap             | grows up (typical)
+------------------+
| Data / BSS       |
+------------------+
| Text / Code      |
+------------------+
Low addresses
```

This is a conceptual layout; actual layouts vary by architecture and OS.

## 6.3 Process creation and termination

A process may create another process. In Unix-like systems, `fork()` creates a child process and `exec()` replaces a process image with a new program. `wait()` allows a parent to collect child termination status.

A process may terminate normally, due to an error, by a signal, or because the OS/user terminates it.

## 6.4 Threads

A thread is the basic unit of CPU execution within a process.

Threads in the same process commonly share:
- Code
- Data and heap
- Address space
- Open files/resources

Each thread has its own:
- Program counter
- Register state
- Stack
- Thread identifier
- Scheduling state

### Benefits of multithreading
- Responsiveness
- Resource sharing
- Economy compared with separate processes
- Scalability on multicore processors

### Multithreading models
- Many-to-one: Many user threads map to one kernel thread.
- One-to-one: Each user thread maps to a kernel thread.
- Many-to-many: Many user threads are multiplexed over a set of kernel threads.

### Thread libraries
Provide APIs for creating and managing threads. Examples include POSIX Pthreads and language/runtime thread libraries.

## 6.5 Race condition

A race condition occurs when the result depends on the timing or interleaving of concurrent operations on shared state.

Example: Two threads increment a shared counter. If both read the same old value before either writes, one increment may be lost.

## 6.6 Critical-section problem

A critical section is code that accesses shared data/resources and must be protected from unsafe concurrent execution.

A correct solution should satisfy:

1. **Mutual exclusion:** At most one process/thread is in the critical section for a given protected resource.
2. **Progress:** If no one is in the critical section and contenders exist, selection of the next entrant cannot be postponed indefinitely.
3. **Bounded waiting:** A contender should not wait forever while others repeatedly enter.

General structure:

```c
do {
    /* entry section */
    /* critical section */
    /* exit section */
    /* remainder section */
} while (1);
```

## 6.7 Peterson's solution

A software solution for two processes using shared variables `flag[2]` and `turn`.

```c
// Conceptual pseudocode for process i; j = 1 - i
flag[i] = true;
turn = j;

while (flag[j] && turn == j) {
    /* busy wait */
}

/* critical section */

flag[i] = false;

/* remainder section */
```

It demonstrates mutual exclusion, progress and bounded waiting under its assumptions. It is mainly a teaching algorithm: modern compilers and CPUs reorder memory operations, so correct real-world implementations require appropriate atomic operations and memory-ordering guarantees.

## 6.8 Hardware synchronization

Atomic hardware instructions can implement locks:
- Test-and-set
- Compare-and-swap (CAS)
- Exchange
- Fetch-and-add

Atomic means the operation appears indivisible to other threads.

## 6.9 Mutex locks

A mutex provides mutual exclusion. A thread locks it before accessing protected state and unlocks it afterward.

A correct program must avoid forgetting to unlock, locking recursively without support, and inconsistent lock ordering.

## 6.10 Semaphores

A semaphore is a synchronization variable accessed through atomic operations.

- `wait()` / P(): decrements when permitted; otherwise blocks or waits.
- `signal()` / V(): increments or wakes a waiter, depending on implementation.

Types:
- Binary semaphore: Values conceptually 0 or 1.
- Counting semaphore: Tracks multiple available instances of a resource.

A mutex and a semaphore are related but not interchangeable in every design: mutexes generally have ownership semantics; semaphores generally do not.

## 6.11 Classic synchronization problems

### Producer-consumer (bounded buffer)
Producers add items to a finite buffer; consumers remove them. Synchronization must prevent overflow, underflow and unsafe concurrent access.

Typical semaphore roles:
- `mutex`: Protect buffer operations.
- `empty`: Count empty slots.
- `full`: Count occupied slots.

### Readers-writers
Multiple readers may read simultaneously, but writers need exclusive access. Different policies trade off reader throughput and writer starvation.

### Dining philosophers
Philosophers alternate between thinking and eating, requiring two neighboring forks. Poor resource acquisition can create deadlock or starvation. Solutions include ordering resources, limiting contenders or using a waiter.

## Part B — File systems

## 6.12 File concept

A file is a named collection of related information stored on secondary storage.

Common attributes:
- Name
- Identifier
- Type
- Location
- Size
- Protection/permissions
- Timestamps
- Owner/user information

## 6.13 File operations

- Create
- Open
- Read
- Write
- Append
- Seek/reposition
- Close
- Rename
- Delete
- Get/set attributes

## 6.14 File access methods

1. **Sequential access:** Records/bytes are processed in order.
2. **Direct/random access:** The program can seek to a location.
3. **Indexed access:** An index helps locate records or blocks.

## 6.15 Directory structures

- Single-level directory
- Two-level directory
- Tree-structured directory
- Acyclic-graph directory
- General graph directory

A directory maps names to file-system objects and metadata.

## 6.16 File-system mounting

Mounting attaches a file system to a directory in the existing directory tree. The mount point becomes the access path to that file system.

## 6.17 File-system implementation

Typical components:
- Boot control block / boot metadata
- Volume control block / superblock
- Directory structures
- File control blocks or inodes
- Data blocks
- Free-space tracking

An inode-style design stores file metadata and block references separately from the filename-to-inode directory mapping.

## 6.18 File allocation methods

### Contiguous allocation
A file occupies consecutive disk blocks.

- Fast sequential and direct access.
- External fragmentation and file-growth difficulty.

### Linked allocation
Each block points to the next block.

- Easy file growth and no external fragmentation of free blocks.
- Poor random access; pointer overhead and reliability concerns.

### Indexed allocation
An index block stores pointers to the file's data blocks.

- Supports direct access.
- Index overhead; large files may need multi-level indexing.

## 6.19 Free-space management

Common approaches:
- Bit map / bit vector
- Linked free list
- Grouping
- Counting contiguous free blocks

## 6.20 File-system consistency and journaling

A crash during metadata updates can leave inconsistent structures. Journaling records intended metadata changes so the system can recover more safely after a crash. Journaling behavior differs by file system and mode; it does not automatically guarantee that every recent user-data write is durable.

## 6.21 File protection

Access control may use:
- Read, write and execute permissions
- Owner/group/other permissions
- Access-control lists (ACLs)
- Capabilities
- Encryption

---

# 7. Memory Management

## 7.1 Memory-management objectives

The OS must:
- Track used and free memory.
- Allocate memory to processes.
- Protect process address spaces.
- Translate logical/virtual addresses to physical addresses.
- Support sharing where permitted.
- Provide virtual memory when physical RAM is limited.

## 7.2 Address binding

A program's instructions and data may be bound to memory addresses at:
- Compile time
- Load time
- Execution time

Execution-time binding requires hardware support such as address translation.

## 7.3 Logical versus physical address

- Logical/virtual address: Generated by the CPU for a process.
- Physical address: Actual location in main memory.

The Memory Management Unit (MMU) translates addresses and enforces access protections.

## 7.4 Contiguous memory allocation

Each process is placed in one continuous physical-memory region.

### Fixed partitioning
Memory is split into fixed partitions.

- Simple.
- Can cause internal fragmentation.

### Variable partitioning
Partitions are created according to process size.

- Better flexibility.
- Can cause external fragmentation.

## 7.5 Fragmentation

- **Internal fragmentation:** Allocated block is larger than the requested amount; unused space is inside the allocated block.
- **External fragmentation:** Free memory exists but is split into small separated holes.

Compaction can reduce external fragmentation if relocation is supported, but it costs time.

## 7.6 Placement algorithms

- First fit: Choose first hole large enough.
- Best fit: Choose smallest hole that is large enough.
- Worst fit: Choose largest available hole.

Their performance depends on workload and implementation; no one strategy is universally best.

## 7.7 Swapping

A process or memory pages may be moved between RAM and secondary storage to manage memory pressure. Traditional whole-process swapping differs from modern paging-based virtual-memory systems.

## 7.8 Paging

Physical memory is divided into fixed-size **frames**. A process's virtual memory is divided into equal-size **pages**.

A page table maps virtual page numbers to physical frame numbers.

```text
Virtual address
+----------------+-------------+
| Page number    | Offset      |
+----------------+-------------+
        |
        v
     Page table
        |
        v
Physical address
+----------------+-------------+
| Frame number   | Offset      |
+----------------+-------------+
```

If page size is \(2^n\) bytes, the lower \(n\) address bits are the offset.

### Address translation example

Suppose:
- Page size = 1024 bytes
- Virtual address = 2500

Then:
- Page number = floor(2500 / 1024) = 2
- Offset = 2500 mod 1024 = 452

If page 2 maps to frame 7:
- Physical address = 7 × 1024 + 452 = 7620

## 7.9 Page-table structure

- Single-level page table
- Multilevel/hierarchical page table
- Hashed page table
- Inverted page table

A Translation Lookaside Buffer (TLB) caches recent virtual-to-physical translations to reduce page-table lookup cost.

## 7.10 Segmentation

A process is divided into logical, variable-sized segments, such as code, data and stack.

A logical address contains:
- Segment number
- Offset

A segment table stores base and limit information. The offset must be within the segment limit.

**Advantages:** Reflects logical program structure and supports segment-level protection/sharing.  
**Disadvantages:** External fragmentation and allocation complexity.

## 7.11 Segmentation with paging

Each logical segment is divided into pages. This combines logical segmentation with fixed-size physical allocation and reduces external fragmentation in physical memory.

## 7.12 Virtual memory

Virtual memory gives each process a virtual address space that is mapped to physical memory and, where needed, secondary storage.

Benefits:
- Programs need not all reside fully in RAM.
- Process isolation.
- Efficient sharing of selected pages.
- Supports large address spaces.

## 7.13 Demand paging

Pages are loaded into RAM only when first accessed.

A page fault occurs when a referenced page is not currently resident or cannot be accessed under the current mapping.

Simplified page-fault handling:
1. CPU references a page.
2. MMU detects a nonresident/invalid mapping.
3. Trap enters the kernel.
4. OS validates the access.
5. OS obtains a free frame or selects a victim.
6. Required page is read from storage if necessary.
7. Page table/TLB state is updated.
8. Faulting instruction is restarted.

An invalid access is not always a recoverable page fault; the OS may terminate or signal the process.

## 7.14 Copy-on-write (COW)

Parent and child initially share physical pages after process creation. A page is copied only when one process attempts to modify a shared copy-on-write page.

Benefits: Avoids unnecessary copying and can make process creation more efficient.

## 7.15 Page-replacement algorithms

When no free frame is available, the OS may replace a page.

### FIFO
Replace the page that entered memory earliest.

- Simple.
- Can exhibit Belady's anomaly: Increasing frame count can increase page faults for some reference strings.

### Optimal
Replace the page whose next use is farthest in the future.

- Produces the minimum possible page faults for a known reference string.
- Not implementable as a general online algorithm because future references are unknown.
- Useful as a theoretical benchmark.

### LRU
Replace the page that has not been used for the longest time in the past.

- Uses recent history as an approximation of future behavior.
- Exact implementation can be expensive.

### Second-chance / Clock
An approximation to LRU using a reference bit and a circular pointer.

## 7.16 Frame allocation

Frames may be allocated using:
- Equal allocation
- Proportional allocation
- Priority allocation

Replacement scope:
- Local replacement: Process replaces one of its own pages.
- Global replacement: Process may take a frame from another process.

## 7.17 Thrashing

Thrashing occurs when the system spends excessive time servicing page faults and moving pages instead of executing useful work.

Causes include insufficient frames for active working sets and excessive multiprogramming.

Controls:
- Working-set model
- Page-fault frequency control
- Reduce degree of multiprogramming
- Add physical memory where appropriate

## 7.18 Working-set model

The working set is the set of pages referenced within a recent window of execution. Keeping a process's active working set resident can reduce page faults.

---

# 8. Deadlocks

## 8.1 What is a deadlock?

A deadlock is a situation in which a set of processes are permanently blocked because each is waiting for a resource or event that can only be provided by another process in the same set.

Example: Process P1 holds resource R1 and waits for R2; P2 holds R2 and waits for R1.

## 8.2 Resource types

- Reusable resources: Can be used by one process at a time and later released, e.g. locks and printers.
- Consumable resources: Produced and consumed, e.g. messages or signals.

A resource may have one or multiple instances.

## 8.3 Four necessary conditions (Coffman conditions)

All four must hold simultaneously for a deadlock to be possible:

1. **Mutual exclusion:** At least one resource is non-shareable.
2. **Hold and wait:** A process holds resources while requesting more.
3. **No preemption:** Resources cannot be forcibly taken away in the relevant model.
4. **Circular wait:** A circular chain of processes exists, each waiting for a resource held by the next.

Breaking at least one condition prevents deadlock under the model.

## 8.4 Resource-allocation graph (RAG)

- Process: Circle.
- Resource type: Rectangle.
- Request edge: Process → Resource.
- Assignment edge: Resource → Process.

For a single instance of each resource type, a cycle indicates deadlock. With multiple instances, a cycle indicates the possibility of deadlock, not necessarily deadlock itself.

## 8.5 Deadlock handling strategies

1. Ignore (ostrich approach) where the expected cost of handling is not justified.
2. Prevention: Ensure at least one necessary condition cannot hold.
3. Avoidance: Allocate only if the resulting state is safe.
4. Detection and recovery: Allow deadlocks, detect them and recover.

## 8.6 Deadlock prevention

Examples:
- Make resources sharable where possible.
- Require a process to request all resources at once, or release held resources before requesting more.
- Allow preemption for suitable resource types.
- Impose a global ordering on resource acquisition to prevent circular wait.

Each strategy has practical costs and may reduce resource utilization or flexibility.

## 8.7 Safe state and unsafe state

A state is **safe** if there exists at least one order in which every process can obtain its remaining resources, finish, and release resources.

An unsafe state is not necessarily deadlocked; it means the system cannot guarantee avoidance using the current safety model.

## 8.8 Banker's algorithm

Banker's algorithm is a deadlock-avoidance method for systems with multiple instances of resource types and known maximum claims.

Data structures:
- `Available`: Available instances of each resource type.
- `Max`: Maximum demand of each process.
- `Allocation`: Resources currently allocated.
- `Need = Max - Allocation`.

Safety algorithm:
1. Set `Work = Available`.
2. Set all `Finish[i] = false`.
3. Find an unfinished process with `Need[i] <= Work`.
4. Pretend it finishes: `Work = Work + Allocation[i]`; set `Finish[i] = true`.
5. Repeat until no such process exists.
6. If every process can finish, the state is safe.

A request is granted only if it is within the process's remaining need, resources are available, and the tentative allocation leaves the system safe.

## 8.9 Deadlock detection

For single-instance resources, a wait-for graph can be used: a cycle indicates deadlock.

For multiple instances, detection algorithms use Available, Allocation and Request-like structures to determine which processes can finish.

## 8.10 Recovery from deadlock

- Terminate all deadlocked processes.
- Terminate one process at a time until the cycle is broken.
- Preempt resources where safe.
- Roll back processes to a checkpoint.

Victim selection may consider priority, work completed, resources held, resources still needed and recovery cost.

## 8.11 Starvation and livelock

- **Starvation:** A process waits indefinitely because resources or CPU time keep going to others.
- **Livelock:** Processes remain active and respond to one another but make no useful progress.
- **Deadlock:** Processes are blocked waiting for one another.

---

# 9. Security and Protection

## 9.1 Security versus protection

**Security** concerns defending the system and information against threats and attacks.

**Protection** concerns controlling how processes/users access system resources.

Protection is one mechanism that supports overall security.

## 9.2 Security goals: CIA triad

1. **Confidentiality:** Prevent unauthorized disclosure.
2. **Integrity:** Prevent unauthorized or improper modification.
3. **Availability:** Ensure authorized users can access services when needed.

Other goals include authenticity, accountability and non-repudiation.

## 9.3 Threats and attacks

- Malware: Viruses, worms, trojans, ransomware, spyware.
- Phishing and social engineering.
- Password attacks.
- Privilege escalation.
- Denial of Service (DoS/DDoS).
- Spoofing and impersonation.
- Eavesdropping and man-in-the-middle attacks.
- Buffer overflow and memory-safety vulnerabilities.
- Insider threats.

## 9.4 Authentication

Authentication verifies identity.

Factors:
- Something you know: Password or PIN.
- Something you have: Security key or token.
- Something you are: Biometric characteristic.

Multi-factor authentication combines independent factor types.

## 9.5 Password security

Good practices:
- Store passwords using a dedicated password-hashing scheme with unique salts.
- Use long, unique passwords.
- Apply rate limiting and secure account recovery.
- Avoid plaintext storage and reversible encryption for password databases.
- Use MFA where possible.

A salt is a random value stored with the password hash. It prevents identical passwords from automatically producing identical stored hashes and frustrates precomputed lookup attacks.

## 9.6 Encryption

Encryption transforms plaintext into ciphertext using a key.

### Symmetric encryption
Same secret key is used for encryption and decryption.

- Fast and useful for bulk data.
- Requires secure key distribution.

### Asymmetric encryption
Uses a public/private key pair.

- Supports key exchange and digital signatures.
- Generally slower than symmetric bulk encryption.

Modern secure protocols combine both approaches.

## 9.7 Hashing

A cryptographic hash maps input data to a fixed-length digest. A secure hash function is designed to make it computationally infeasible to recover the input or find collisions.

Hashing is not encryption: there is no decryption key.

## 9.8 Digital signatures

A digital signature uses a private key to sign data and a corresponding public key to verify it. It supports integrity, origin authentication and non-repudiation properties under appropriate assumptions.

## 9.9 Access-control models

### Access matrix
Rows represent subjects (users/processes); columns represent objects (files/devices). Each cell describes permitted operations.

### Access Control List (ACL)
Each object stores a list of subjects and their allowed operations.

### Capability list
A subject holds unforgeable references/tokens specifying which objects it can access and how.

### Role-Based Access Control (RBAC)
Permissions are assigned to roles; users receive roles.

### Principle of least privilege
Give each user/process only the permissions needed to perform its task.

## 9.10 Protection domains

A protection domain defines the set of objects a process can access and the operations it can perform. Domain switching should be controlled.

## 9.11 Security design principles

- Least privilege
- Fail-safe defaults
- Complete mediation
- Separation of privilege
- Economy of mechanism
- Open design
- Defense in depth
- Secure defaults

## 9.12 Case-study discussion points

When studying Windows, Linux, Android or another OS, compare:
- User and kernel privilege separation
- User authentication
- File permissions and ACLs
- Process isolation
- Application sandboxing
- Secure boot and updates
- Encryption support
- Audit/logging
- Vulnerability response

No operating system is automatically secure in every configuration; security depends on design, implementation, updates and usage.

---

# 10. Beyond the Core — Advanced Operating Systems

## 10.1 Advanced CPU scheduling

Scheduling goals may include:
- High CPU utilization
- High throughput
- Low turnaround time
- Low waiting time
- Low response time
- Fairness
- Deadline satisfaction

### Preemptive versus non-preemptive
- Non-preemptive: Running task keeps CPU until it blocks, finishes or yields.
- Preemptive: OS may interrupt a running task and schedule another.

### Common algorithms

**FCFS (First-Come, First-Served):** Processes execute in arrival order. Simple but may cause convoy effect.

**SJF (Shortest Job First):** Chooses the shortest next CPU burst. Optimal for average waiting time under the classic assumptions when burst lengths are known, but future burst length is generally estimated.

**SRTF (Shortest Remaining Time First):** Preemptive SJF.

**Priority scheduling:** Highest-priority eligible task runs. Starvation can occur; aging gradually increases waiting tasks' priority.

**Round Robin:** Each ready process receives a time quantum. A very large quantum approaches FCFS; a very small quantum causes high context-switch overhead.

**Multilevel queue:** Separate ready queues for different process classes.

**Multilevel feedback queue:** Processes can move between queues based on behavior and policy.

### Scheduling metrics

- Turnaround time = Completion time − Arrival time
- Waiting time = Turnaround time − CPU burst time (for a single CPU-burst model)
- Response time = First CPU start time − Arrival time
- Throughput = Completed processes / Unit time
- CPU utilization = Busy CPU time / Total observed time × 100%

## 10.2 Real-time scheduling

- Rate Monotonic Scheduling (RMS): Fixed priorities based on task period; shorter period gets higher priority.
- Earliest Deadline First (EDF): Dynamic priority based on nearest deadline.
- Priority inversion: A high-priority task waits for a lock held by a lower-priority task.
- Priority inheritance: Temporarily raises the lock holder's priority to reduce inversion.

## 10.3 Advanced synchronization

- Spinlock: Waits by repeatedly checking a lock; useful for very short waits in suitable contexts.
- Read-write lock: Allows multiple readers or an exclusive writer.
- Condition variable: Lets threads sleep until a condition may be true; always recheck the condition in a loop.
- Barrier: Threads wait until all participants reach a synchronization point.
- Lock-free algorithm: System-wide progress is guaranteed despite some thread delays.
- Wait-free algorithm: Each operation completes in a bounded number of its own steps.

## 10.4 Memory-management internals

### Kernel memory allocation
Kernels use specialized allocators for objects and pages. Examples of general techniques include buddy allocation and slab-style allocation.

### Buddy system
Memory is split into power-of-two-sized blocks. Blocks can be split and coalesced with their buddies. It makes merging efficient but can cause internal fragmentation.

### Slab allocation
Caches frequently used kernel object types to reduce allocation overhead and fragmentation.

### NUMA
In Non-Uniform Memory Access systems, memory access latency depends on which CPU/socket accesses which memory node. NUMA-aware scheduling and allocation improve locality.

### Huge pages
Larger page sizes can reduce TLB pressure for suitable workloads, but may increase memory waste and allocation complexity.

## 10.5 Storage and disk scheduling

Disk scheduling algorithms are mainly relevant to rotating disks; SSDs have different performance characteristics.

- FCFS: Serve requests in arrival order.
- SSTF: Serve the request nearest the current head position.
- SCAN: Head moves in one direction servicing requests, then reverses.
- C-SCAN: Services in one direction, then returns to the start without servicing on the return.
- LOOK: Like SCAN, but reverses at the last pending request.
- C-LOOK: Circular LOOK variant.

For a request sequence, calculate total head movement as the sum of absolute differences between consecutive head positions.

## 10.6 I/O subsystem

- Device drivers provide OS-specific interfaces to devices.
- Interrupts notify the CPU of events.
- Polling repeatedly checks device status.
- DMA supports bulk transfer.
- Buffering handles speed differences.
- Caching retains frequently used data.
- Spooling queues work for a device such as a printer.

## 10.7 Advanced file systems

Study:
- Journaling and log-structured designs
- Copy-on-write file systems
- Snapshots
- Checksums and data integrity
- RAID levels
- Distributed file systems
- Network file systems
- File-system quotas
- Encryption at rest

## 10.8 Distributed systems concepts

- Transparency: Hide some distribution details.
- Replication: Keep multiple copies of data/services.
- Consistency: Define how updates become visible.
- Availability: Ability to respond to requests.
- Fault tolerance: Continue operating despite failures.
- Consensus: Nodes agree on a value/state under specified assumptions.
- Distributed deadlock: Processes on different machines wait in a cycle.

A distributed system must account for network partitions, message delay, node failure and clock uncertainty.

## 10.9 Virtualization and containers

**Virtual machine:** Virtualizes hardware and runs a guest OS.

**Container:** Isolates applications while sharing the host kernel, using OS mechanisms such as namespaces and resource controls on Linux.

| Virtual machine | Container |
|---|---|
| Typically includes guest kernel | Shares host kernel |
| Strong hardware-level abstraction | OS-level isolation |
| Often heavier | Often lighter |
| Can run a different guest OS family supported by hypervisor | Requires compatible host kernel interface |

Containers are not simply smaller VMs; their isolation and security properties differ.

## 10.10 Cloud operating environments

Cloud platforms combine virtualization, containers, orchestration, distributed storage, networking and identity/access management.

Key ideas:
- Elastic resource allocation
- Multi-tenancy
- Autoscaling
- Service discovery
- Fault domains
- Monitoring and observability
- Infrastructure as code

## 10.11 Kernel architecture and Linux internals

Linux is commonly described as a monolithic but modular kernel.

Important concepts:
- System-call interface
- Process scheduler
- Virtual memory subsystem
- VFS (Virtual File System)
- Device drivers
- Networking stack
- Loadable kernel modules
- cgroups and namespaces

### Linux process states (simplified)
- Running/runnable
- Interruptible sleep
- Uninterruptible sleep
- Stopped
- Zombie

A zombie has terminated but still has an entry containing status information awaiting collection by its parent.

## 10.12 OS security internals

Advanced topics:
- Address Space Layout Randomization (ASLR)
- Data Execution Prevention / NX
- Stack canaries
- Sandboxing
- Mandatory Access Control
- Secure Boot
- Kernel hardening
- Code signing
- System auditing
- Patch management

---

# 11. Linux and Practical OS Commands

Commands below are for learning. Some require administrator privileges; inspect commands before running them.

## 11.1 Navigation and files

```bash
pwd                 # Show current directory
ls -la              # List files, including hidden files
cd /path            # Change directory
mkdir practice      # Create directory
touch notes.txt     # Create empty file
cp a.txt b.txt      # Copy
mv a.txt b.txt      # Move or rename
rm file.txt         # Delete a file
cat notes.txt       # Display file
less notes.txt      # Read page by page
```

## 11.2 Process commands

```bash
ps aux              # List processes
top                 # Interactive process monitor
kill PID            # Send default termination signal
kill -9 PID         # Force kill (use only when necessary)
jobs                # List shell jobs
bg                  # Resume job in background
fg                  # Bring job to foreground
nice -n 10 command  # Start with adjusted niceness
```

## 11.3 Memory and storage

```bash
free -h             # Memory usage
df -h               # File-system free space
du -sh directory    # Directory size
lsblk               # Block devices
mount               # Mounted file systems
```

## 11.4 System information

```bash
uname -a            # Kernel/system information
uptime              # Uptime and load averages
whoami              # Current user
id                  # User and group IDs
date                # Date/time
dmesg               # Kernel ring-buffer messages (permissions vary)
```

## 11.5 Permissions

```bash
chmod 755 script.sh
chmod u+x script.sh
chown user:group file.txt
```

Permission digits:
- 4 = read
- 2 = write
- 1 = execute

For example, `755` means owner has read/write/execute; group and others have read/execute.

## 11.6 Shell scripting basics

```bash
#!/usr/bin/env bash

echo "Operating Systems practice"

for i in 1 2 3 4 5
do
    echo "Iteration: $i"
done
```

Shell scripts automate command sequences. Learn variables, quoting, exit codes, conditionals, loops, functions, pipes, redirection and permissions.

---

# 12. Important Comparisons

| Pair | Key difference |
|---|---|
| Program vs process | Passive instructions vs active execution |
| Process vs thread | Separate process address space vs execution unit sharing a process |
| Multiprogramming vs multitasking | CPU utilization through overlap vs interactive time-sliced execution emphasis |
| Multiprocessing vs multithreading | Multiple processing units vs multiple threads |
| User mode vs kernel mode | Restricted vs privileged execution |
| Interrupt vs exception | Usually asynchronous event vs synchronous instruction-related event |
| Mutex vs semaphore | Ownership lock vs signaling/resource-count primitive |
| Deadlock vs starvation | Circular waiting vs indefinite unfair waiting |
| Paging vs segmentation | Fixed-size pages vs logical variable-size segments |
| Internal vs external fragmentation | Waste inside allocated block vs scattered free holes |
| Logical vs physical address | Process-visible address vs RAM address |
| Paging vs swapping | Page-level mapping/transfer vs moving larger process regions |
| FIFO vs LRU | Oldest loaded page vs least recently used page |
| Security vs protection | Overall defense vs controlled resource access |
| Authentication vs authorization | Verify identity vs decide permissions |
| Encryption vs hashing | Reversible with key vs one-way digest |
| VM vs container | Guest OS abstraction vs shared host kernel isolation |

---

# 13. Numerical Problem Formula Sheet

## 13.1 CPU scheduling

- Turnaround Time (TAT) = Completion Time − Arrival Time
- Waiting Time (WT) = Turnaround Time − CPU Burst Time
- Response Time (RT) = First Start Time − Arrival Time
- Average WT = Sum of WT / Number of processes
- Average TAT = Sum of TAT / Number of processes

For processes with multiple CPU bursts and I/O, waiting time should be computed from the full timeline rather than blindly subtracting one burst.

## 13.2 Paging

- Page number = floor(Virtual address / Page size)
- Offset = Virtual address mod Page size
- Physical address = Frame number × Page size + Offset
- Number of offset bits = log2(Page size), when page size is a power of two.
- Number of pages = Virtual address-space size / Page size.

## 13.3 Page-fault rate

Page-fault rate = Number of page faults / Total memory references.

Effective access time depends on memory access time, page-fault probability and page-fault service time. A page fault is typically far more expensive than a memory access.

## 13.4 Disk scheduling

Total head movement = Sum of absolute differences between consecutive head positions.

## 13.5 Banker’s algorithm

Need = Max − Allocation.

A process can finish in the safety check when Need is less than or equal to Work for every resource type.

## 13.6 Synchronization

For a counting semaphore, the conceptual count represents available resource instances, subject to the semaphore implementation and waiting queue.

---

# 14. Practice Questions

## 14.1 Fundamentals

1. Define an operating system and explain its objectives.
2. Explain the OS as a resource manager and as an abstraction layer.
3. Differentiate user mode and kernel mode.
4. Explain interrupt handling and system-call execution.
5. Compare batch, multiprogramming and time-sharing systems.
6. Explain the booting process.
7. Compare monolithic, layered and microkernel architectures.
8. Explain virtual machines and hypervisors.

## 14.2 Process management

1. Define a process. Explain the process-state diagram.
2. Explain PCB and context switching.
3. Differentiate process and thread.
4. Explain process creation and termination.
5. Compare shared-memory and message-passing IPC.
6. Explain race conditions and critical-section requirements.
7. Explain Peterson's solution and its assumptions.
8. Explain mutex locks and semaphores.
9. Discuss producer-consumer, readers-writers and dining-philosophers problems.
10. Solve FCFS, SJF, SRTF, priority and Round Robin scheduling problems.

## 14.3 File systems

1. Explain file attributes and operations.
2. Compare sequential, direct and indexed access.
3. Explain directory structures.
4. Compare contiguous, linked and indexed allocation.
5. Explain free-space management.
6. Explain inodes and file-system mounting.
7. What is journaling? Why is it useful?

## 14.4 Memory management

1. Explain logical and physical addresses.
2. Differentiate internal and external fragmentation.
3. Solve first-fit, best-fit and worst-fit allocation problems.
4. Explain paging with address translation.
5. Solve page-number and offset problems.
6. Explain segmentation and segmentation with paging.
7. Explain demand paging and page-fault handling.
8. Compare FIFO, Optimal, LRU and Clock page replacement.
9. Explain Belady's anomaly.
10. Explain frame allocation and thrashing.

## 14.5 Deadlocks

1. Define deadlock and explain its four necessary conditions.
2. Draw and explain a resource-allocation graph.
3. Compare prevention, avoidance, detection and recovery.
4. Explain safe and unsafe states.
5. Solve Banker's algorithm safety and resource-request problems.
6. Explain deadlock detection for single and multiple resource instances.
7. Differentiate deadlock, starvation and livelock.

## 14.6 Security and protection

1. Differentiate security and protection.
2. Explain the CIA triad.
3. Explain authentication and authorization.
4. Compare symmetric and asymmetric encryption.
5. Explain hashing and digital signatures.
6. Explain ACLs, capabilities and RBAC.
7. Discuss common security attacks and defenses.
8. Explain least privilege and defense in depth.

## 14.7 Advanced practice

1. Explain NUMA and why locality matters.
2. Compare virtual machines and containers.
3. Explain Linux process states.
4. Explain copy-on-write and memory overcommit.
5. Compare SCAN, C-SCAN, LOOK and C-LOOK.
6. Explain priority inversion and priority inheritance.
7. Discuss distributed-system fault tolerance.
8. Explain kernel modules and the VFS.

---

# 15. Glossary

| Term | Meaning |
|---|---|
| OS | Operating System |
| Kernel | Privileged core of the OS |
| Shell | Command/user interface |
| CPU | Central Processing Unit |
| PCB | Process Control Block |
| PID | Process Identifier |
| IPC | Interprocess Communication |
| CPU burst | Period of CPU execution |
| I/O burst | Period spent performing/waiting for I/O |
| Context switch | Save and restore execution context |
| Critical section | Code accessing protected shared state |
| Mutex | Mutual-exclusion lock |
| Semaphore | Synchronization/resource-count primitive |
| Race condition | Result depends on execution timing |
| Deadlock | Processes permanently wait on one another |
| Starvation | Indefinite waiting due to unfair allocation |
| MMU | Memory Management Unit |
| RAM | Random Access Memory |
| TLB | Translation Lookaside Buffer |
| Page | Fixed-size virtual-memory unit |
| Frame | Fixed-size physical-memory unit |
| Page fault | Trap caused by a page access requiring OS handling |
| Thrashing | Excessive paging that reduces useful execution |
| DMA | Direct Memory Access |
| VFS | Virtual File System |
| ACL | Access Control List |
| RBAC | Role-Based Access Control |
| RTOS | Real-Time Operating System |
| VM | Virtual Machine |
| NUMA | Non-Uniform Memory Access |

---

# 16. References

Use authoritative documentation and textbooks to deepen each topic. Check the exact VTU scheme and course code applicable to your academic year before using the module list for examination preparation.

1. **VTU official 2025 B.E. CSE scheme (2025–26):** https://vtu.ac.in/pdf/2025syll3to8/34csesch.pdf — confirms III Semester course 1BCS304, Operating Systems, 3 lecture hours/week, 3 credits, CIE 50 and SEE 50.
2. **VTU official website — Schemes and syllabus:** https://vtu.ac.in/en/b-e-scheme-syllabus/
3. **Operating System Concepts** — Abraham Silberschatz, Peter B. Galvin and Greg Gagne.
4. **Modern Operating Systems** — Andrew S. Tanenbaum and Herbert Bos.
5. **Operating Systems: Three Easy Pieces** — Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau: https://pages.cs.wisc.edu/~remzi/OSTEP/
6. **Linux man-pages:** https://man7.org/linux/man-pages/
7. **The Linux Kernel documentation:** https://docs.kernel.org/
8. **POSIX specifications:** https://pubs.opengroup.org/onlinepubs/9799919799/

---

## Suggested practical implementations

Implement these in C to connect theory with programming:

- FCFS, SJF, SRTF, Priority and Round Robin CPU scheduling
- Producer-consumer using semaphores
- Readers-writers synchronization
- Banker's algorithm
- First-fit, best-fit and worst-fit memory allocation
- FIFO, LRU and Optimal page replacement
- SCAN and C-SCAN disk scheduling
- Basic Linux shell commands and Bash scripts

## Learning checklist

- [ ] Explain what an OS does without memorized definitions.
- [ ] Draw process-state and system-structure diagrams.
- [ ] Understand system calls and context switching.
- [ ] Solve CPU-scheduling numerical problems.
- [ ] Explain threads, race conditions and semaphores.
- [ ] Compare file allocation techniques.
- [ ] Solve paging and page-replacement problems.
- [ ] Solve Banker's algorithm problems.
- [ ] Explain authentication, encryption and access control.
- [ ] Implement core OS algorithms in C.
- [ ] Explore Linux processes, memory, files and permissions.

---

*End of Operating Systems Notes.*
