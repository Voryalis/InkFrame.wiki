This page documents the process of building **KindleTool** on Windows using **MSYS2 / MinGW-w64**, and why this step became one of the most time-consuming parts of the project.

The intent is to record practical issues encountered, not to critique the tool itself.

---

## Why KindleTool Was Required

KindleTool is the de facto utility for working with Kindle update packages. It is required to:

- create custom `.bin` update files
- bundle installer scripts and payloads
- target specific Kindle hardware platforms
- interact with Amazon’s OTA update format

For the InkFrame autostart design, KindleTool was necessary to install system-level files without relying on launchers or UI interaction.

---

## Initial Assumption: Prebuilt Binary

The initial assumption was that KindleTool would be available as a ready-to-use Windows binary.

In practice:

- the downloaded archive contained **source code only**
- no executable was provided
- building from source was mandatory

This was not immediately obvious from existing guides.

---

## Build Environment

The build was performed on:

- Windows 10
- MSYS2
- MinGW-w64 (x86_64 toolchain)

Using MSYS2 was a deliberate choice to avoid virtual machines or a separate Linux host.

---

## MSYS2 Environment Selection

A critical early issue was shell selection.

KindleTool only built successfully when using:

- the **MINGW64** shell
- not the default MSYS shell

Indicators of a correct environment included:

- `MSYSTEM=MINGW64`
- `gcc` resolving to `/mingw64/bin/gcc`

Using the wrong shell resulted in misleading or partial failures.

---

## Dependency Discovery

Several required dependencies were not installed by default.

### libarchive

The first hard failure occurred due to missing archive headers.

Resolution required explicitly installing the MinGW-w64 build of libarchive.

---

### nettle and gmp

Subsequent failures revealed missing cryptographic dependencies.

KindleTool relies on nettle for hashing and signature operations, which in turn depends on gmp.

These libraries are expected implicitly on Linux systems but must be installed manually in MSYS2.

---

## POSIX Assumptions

Beyond missing libraries, the source code made several assumptions about POSIX availability.

One notable example was reliance on constants that are normally provided by Unix-like environments but are not guaranteed under MinGW.

These assumptions did not manifest as configuration errors, but as compile-time failures.

---

## Source-Level Intervention

At this stage, resolving build failures required reading the source and identifying where POSIX expectations leaked into the code.

Minimal, targeted fixes were applied to bridge these gaps without altering program behavior.

These changes are documented separately in the POSIX fixes page.

---

## Successful Build

After resolving:

- environment mismatches
- missing dependencies
- POSIX compatibility issues

KindleTool compiled successfully and produced a functional Windows executable.

From this point onward:

- update packages could be generated reliably
- device targeting worked as expected
- remaining failures were attributable to Kindle firmware behavior rather than tooling

---

## Observations

- KindleTool is fundamentally Linux-oriented
- Windows support exists, but is implicit rather than documented
- Error messages often indicate symptoms rather than root causes
- Tooling friction outweighed the complexity of the original goal

---