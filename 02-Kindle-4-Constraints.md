This project targets the **Kindle 4 Non-Touch (D01100, FW 4.1.4)**.  
While the hardware is simple, the platform is unusually restrictive for any form of automation or system modification.

This page summarizes the constraints that shaped the rest of the project.

---

## Hardware Constraints

- **Display:** 600×800 grayscale e-ink  
- **Refresh behavior:** full refresh causes flashing; partial refresh is limited  
- **Memory:** very limited RAM, no swap  
- **Storage:** slow internal flash  

The device is well-suited for static or infrequently changing content, but hostile to anything resembling a UI loop or background service.

---

## System Constraints

### Read-only Root Filesystem
- `/` is mounted read-only by default
- Must be explicitly remounted writable (`mntroot rw`)
- Any mistake at this layer risks a non-booting device

This complicates:
- autostart mechanisms
- persistent system services
- iterative experimentation

---

### Init / Boot Behavior
- Non-standard init sequence
- Minimal BusyBox userland
- Limited hooks exposed without additional helpers

There is no supported “user service” layer comparable to systemd, launchd, etc.

---

## Amazon Update System (OTA)

The Kindle OTA system is:
- strict about package structure
- stateful (failed updates are cached)
- inconsistent about exposing the “Update Your Kindle” menu

Observed behavior includes:
- valid OTA packages failing silently
- update menu becoming permanently greyed out
- version bumps not always restoring installability

As a result, OTA-based workflows are fragile on Kindle 4.

---

## Tooling Constraints

### Linux-First Toolchain
Most Kindle tooling:
- assumes a Linux host
- relies on POSIX behavior
- is lightly documented and largely unmaintained

Building and using these tools on Windows introduces additional friction, especially when compiling from source.

---

### Fragmented Documentation
Relevant information is spread across:
- old MobileRead forum threads
- partially obsolete GitHub repositories
- archived wiki pages

There is no single authoritative reference, which makes trial-and-error unavoidable.

---

## Implications for This Project

These constraints directly influenced design decisions:

- Autostart is non-trivial and brittle
- “Simple scripts” require system-level access
- Multiple installation strategies must be evaluated
- Stability ultimately outweighs architectural elegance

What appears to be a straightforward slideshow project is, in practice, a constrained embedded Linux problem.

---
