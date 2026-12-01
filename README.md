<h1 align="center">Uroš</h1>

<p align="center">
  <strong>Rust. Swift. Assembly.</strong>
</p>

<p align="center">
  Systems programming · Operating systems · Virtualization
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-8C3822?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Assembly-252525?style=for-the-badge&logo=arm&logoColor=white" alt="Assembly">
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#languages">Languages</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#open-source">Open Source</a> ·
  <a href="#direction">Direction</a>
</p>

---

## About

I'm a software developer with a particular interest in systems
programming, computer architecture, operating systems, and
virtualization.

My personal projects are built exclusively with **Rust**, **Swift**,
and **Assembly**. These three languages form the foundation of my
development stack, from bare-metal execution to native software.

I use other languages when contributing to existing projects,
adapting to their architecture, conventions, and technology stack.

I'm interested in understanding how software works beneath its
abstractions, making deliberate architectural decisions, and
building software with correctness and maintainability in mind.

## Languages

<table>
  <tr>
    <td width="33%" align="center">
      <img src="https://img.shields.io/badge/Rust-8C3822?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
      <h3>Systems</h3>
      <p>
        Operating system kernels, systems software, memory management,
        concurrency, and command-line tooling.
      </p>
    </td>
    <td width="33%" align="center">
      <img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift">
      <h3>Native</h3>
      <p>
        macOS software, hardware virtualization, native applications,
        and platform-level integrations.
      </p>
    </td>
    <td width="33%" align="center">
      <img src="https://img.shields.io/badge/Assembly-252525?style=for-the-badge&logo=arm&logoColor=white" alt="Assembly">
      <h3>Bare Metal</h3>
      <p>
        AArch64 architecture, boot sequences, exception handling,
        context switching, and direct hardware interaction.
      </p>
    </td>
  </tr>
</table>

Three languages, different levels of abstraction, one consistent
approach to building software.

## Projects

### [Aegis](https://github.com/itssuross/aegis)

<img src="https://img.shields.io/badge/Rust-8C3822?style=flat-square&logo=rust&logoColor=white" alt="Rust"> <img src="https://img.shields.io/badge/Assembly-252525?style=flat-square&logo=arm&logoColor=white" alt="Assembly">

**Freestanding ARM64 operating system kernel**

A bare-metal operating system kernel built with Rust and AArch64
assembly, targeting QEMU's `virt` platform without external crate
dependencies.

- Four-core symmetric multiprocessing and preemptive scheduling
- Higher-half kernel mapping and per-process virtual address spaces
- Physical frame allocation and IRQ-safe heap management
- Concurrent EL0 ELF64 userspace execution
- Dynamic memory mapping and process lifecycle management
- System calls, software signals, file descriptors, and IPC
- Persistent AegisFS filesystem and VirtIO device drivers
- Interactive kernel and userspace shells
- Automated QEMU regression testing

[Repository](https://github.com/itssuross/aegis) ·
[Releases](https://github.com/itssuross/aegis/releases) ·
[Test Suite](https://github.com/itssuross/aegis/blob/main/scripts/test-qemu.sh)

---

### [Kestrel](https://github.com/itssuross/kestrel)

<img src="https://img.shields.io/badge/Swift- F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">

**Native Apple Silicon hypervisor**

A native macOS hypervisor implemented in Swift, using Apple's
Hypervisor.framework to execute AArch64 kernels and firmware
through hardware-assisted virtualization.

- ARM64 Linux, ELF64, raw binary, and UEFI firmware support
- Up to eight virtual CPUs
- Software GICv2 and hardware-backed GICv3
- VirtIO block, network, and entropy devices
- Guest EL2 execution on compatible hardware
- Device tree generation and persistent firmware storage
- Integrated GDB remote debugging
- Zero external Swift package dependencies
- XCTest verification and Homebrew distribution

[Repository](https://github.com/itssuross/kestrel) ·
[Releases](https://github.com/itssuross/kestrel/releases) ·
[Documentation](https://github.com/itssuross/kestrel/tree/main/docs) ·
[Homebrew Tap](https://github.com/itssuross/homebrew-tap)

---

### [Talos](https://github.com/itssuross/talos)

<img src="https://img.shields.io/badge/Assembly-252525?style=flat-square&logo=arm&logoColor=white" alt="Assembly">

**Pure AArch64 assembly operating system kernel**

A bare-metal kernel implemented entirely in ARM64 assembly,
including its standalone userspace programs.

No C. No Rust. No external libraries.

- Exception-level transitions and exception vector handling
- Four-core preemptive SMP scheduling
- Stage-1 virtual memory and EL0 execution
- ELF64 executable loading and documented syscall ABI
- Kernel-managed pipes and asynchronous software signals
- Persistent TalosDiskFS and embedded TalosFS
- Interactive shell with job control and I/O redirection
- LLVM and GNU toolchain compatibility
- Automated CI and adversarial regression testing

Talos explores operating system mechanisms without relying on
higher-level programming language abstractions.

[Repository](https://github.com/itssuross/talos) ·
[Releases](https://github.com/itssuross/talos/releases) ·
[Architecture](https://github.com/itssuross/talos/blob/main/docs/ARCHITECTURE.md) ·
[ABI](https://github.com/itssuross/talos/blob/main/docs/ABI.md)

## Technical Interests

| Domain | Focus |
| :--- | :--- |
| **Operating systems** | Kernel architecture, scheduling, syscalls, IPC |
| **Computer architecture** | AArch64, exception levels, processor behavior |
| **Memory management** | MMUs, page tables, allocation, address spaces |
| **Virtualization** | Hardware-assisted execution, vCPUs, virtual devices |
| **Concurrency** | SMP, atomics, synchronization, memory ordering |
| **Hardware interfaces** | MMIO, VirtIO, GIC, PL011, PSCI |
| **Native software** | macOS applications, system frameworks, CLI tooling |
| **Language design** | Compilers, type systems, runtimes, semantics |

## Toolchain

<p>
  <img src="https://img.shields.io/badge/Cargo-252525?style=flat-square&logo=rust&logoColor=white" alt="Cargo">
  <img src="https://img.shields.io/badge/SwiftPM-252525?style=flat-square&logo=swift&logoColor=F05138" alt="Swift Package Manager">
  <img src="https://img.shields.io/badge/LLVM-252525?style=flat-square&logo=llvm&logoColor=white" alt="LLVM">
  <img src="https://img.shields.io/badge/QEMU-252525?style=flat-square&logo=qemu&logoColor=FF6600" alt="QEMU">
  <img src="https://img.shields.io/badge/macOS-252525?style=flat-square&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Linux-252525?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux">
  <img src="https://img.shields.io/badge/Git-252525?style=flat-square&logo=git&logoColor=F05032" alt="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-252525?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Homebrew-252525?style=flat-square&logo=homebrew&logoColor=FBB040" alt="Homebrew">
</p>

Clang · LLD · GNU binutils · GDB · LLDB · Make · XCTest · Hypervisor.framework

## Open Source

Although my personal development stack is centered exclusively on
Rust, Swift, and Assembly, my contributions are not restricted
by language.

When contributing to an existing project, I work with its established
technology stack rather than imposing my own preferences.

### [Atrium](https://github.com/itssljk/atrium)

A customizable browser start page.

My contributions focus on accessibility, correctness, asynchronous
behavior, search functionality, and settings management.

| Selected contribution | Pull request |
| :--- | :--- |
| Validate shortcuts during backup restoration | [#32](https://github.com/itssljk/atrium/pull/32) |
| Support native search suggestion activation | [#30](https://github.com/itssljk/atrium/pull/30) |
| Improve search contrast across wallpapers | [#28](https://github.com/itssljk/atrium/pull/28) |
| Respect reduced-motion preferences | [#24](https://github.com/itssljk/atrium/pull/24) |
| Improve keyboard accessibility | [#23](https://github.com/itssljk/atrium/pull/23) |
| Preserve keyboard focus in preferences | [#18](https://github.com/itssljk/atrium/pull/18) |
| Prevent stale asynchronous search results | [#7](https://github.com/itssljk/atrium/pull/7) |

[All merged contributions](https://github.com/itssljk/atrium/pulls?q=is%3Apr+is%3Amerged+author%3Aitssuross) ·
[Upstream](https://github.com/itssljk/atrium) ·
[Fork](https://github.com/itssuross/atrium)

## Engineering Philosophy

- Understand abstractions rather than merely consume them.
- Prioritize correctness over unnecessary complexity.
- Make architectural constraints and invariants explicit.
- Introduce dependencies deliberately.
- Treat testing and documentation as part of implementation.
- Build software that is maintainable, understandable, and reproducible.

## Direction

My long-term goal is to design and implement a programming
language of my own.

I'm interested in the complete language implementation process,
from syntax and semantics through parsing, type checking,
intermediate representation, code generation, and runtime design.

I want to explore the relationship between programming languages,
compiler architecture, operating systems, and the hardware
on which they execute.

Not everything I build is public. This profile represents the
work I have chosen to publish.

---

<p align="center">
  <strong>Rust · Swift · Assembly</strong>
</p>

<p align="center">
  <sub>From bare metal to native software.</sub>
</p>
