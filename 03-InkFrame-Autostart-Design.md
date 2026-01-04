# 📘 03 – InkFrame Autostart Design

InkFrame was conceived as a fully autonomous, time-aware image display running on a Kindle 4, without relying on user interaction, UI components, or external launchers.

This page documents the intended system design before tooling limitations and firmware behavior dictated a change in approach.

---

## Design Goals

The InkFrame design aimed to achieve the following:

- Automatic startup on device boot
- No visible Kindle UI or user-facing controls
- Full-screen image rendering using the native e-ink display
- Periodic image rotation
- Image selection influenced by time of day
- Long-term unattended operation

The target behavior was that of a single-purpose appliance rather than an interactive device.

---

## Architectural Overview

The design was intentionally split into three conceptual layers:

1. Runtime image display logic  
2. Boot-time system integration  
3. One-time installation mechanism  

This separation allowed the display logic to remain simple while isolating system-level concerns.

---

## Runtime Display Logic (`inkframe.sh`)

At runtime, InkFrame was implemented as a lightweight shell process responsible for:

- Determining the current local time
- Mapping the time to a predefined period (morning, day, night)
- Selecting an image from the corresponding directory
- Rendering the selected image directly to the display using the Kindle’s native framebuffer interface
- Remaining active for the lifetime of the system session

The script was designed to avoid maintaining state between iterations and to minimize system load.

---

## Image Layout on User Storage

Images were stored on the user-visible partition under:

- `/mnt/us/inkframe/images/morning`
- `/mnt/us/inkframe/images/day`
- `/mnt/us/inkframe/images/night`

Each directory corresponded to a time-of-day bucket.

Image constraints were kept conservative:

- Native screen resolution (600×800)
- Grayscale PNG or JPEG formats
- Limited image counts to reduce directory traversal overhead

---
## Display Control Considerations

InkFrame relied on direct screen rendering rather than higher-level UI components.  
This approach assumes exclusive control over the display surface and avoids interaction with the Kindle’s application framework.

While effective in principle, this technique is sensitive to firmware behavior and internal framework restarts.

---

## Boot-Time Integration

To ensure unattended operation, InkFrame was designed to start automatically during the system boot sequence.

The intended mechanism followed established Kindle conventions:

- Installation of a small init script under `/etc/init.d`
- Registration via a symbolic link in `/etc/rc5.d`
- Background execution of the runtime display process

This required temporary write access to the normally read-only root filesystem.

---

## Installation Model

The original installation strategy relied on a custom Kindle update package built with KindleTool.

The installer’s responsibilities included:

- Temporarily remounting the root filesystem as writable
- Placing boot scripts and runtime files
- Restoring the filesystem to a read-only state

This approach avoided the need for interactive launchers but depended heavily on reliable OTA behavior.

---

## Assumptions and Limitations

The design implicitly assumed:

- Predictable OTA update handling
- Stable boot sequencing
- Tolerance for a persistent background process

On the Kindle 4 platform, these assumptions proved optimistic.

---

## Current Status

The InkFrame autostart design was implemented and tested at the script level but ultimately archived due to:

- OTA update unreliability
- Fragile boot-time integration
- Disproportionate tooling overhead

The design and code remain documented in this repository as a reference for future experimentation.

---

