This page explains the decision to abandon the InkFrame autostart approach and adopt the screensaver hack as the primary, stable solution.

The decision was driven by platform behavior rather than shortcomings in the original design.

---

## Context

By this stage of the project:

- the InkFrame runtime logic was complete
- KindleTool was successfully built on Windows
- OTA update packages could be generated
- POSIX compatibility issues had been resolved

Despite this, system-level installation remained unreliable due to OTA behavior on the Kindle 4.

The remaining obstacle was not technical feasibility, but operational stability.

---

## Requirements Revisited

Re-evaluating the original goals revealed that:

- the device did not need continuous execution
- strict boot-time autostart was optional
- unattended operation mattered more than architectural purity
- image display reliability was the primary objective

This opened the door to simpler mechanisms already supported by the device.

---

## Screensaver Mechanism Characteristics

The Kindle screensaver system has several properties that make it attractive:

- it is officially supported by the firmware
- it does not rely on background processes
- it survives reboots without special handling
- it operates entirely on the user-visible partition
- it requires no modification of the root filesystem

These characteristics directly address the failure points encountered with OTA-based installs.

---

## Screensaver Hack Overview

The screensaver hack allows replacing the default Kindle screensavers with user-provided images by:

- installing a single update package once
- placing images in a known directory
- controlling behavior via marker files

Once installed, no further system modification is required.

---

## Stability Advantages

Compared to the InkFrame autostart design, the screensaver approach offers:

- predictable behavior across reboots
- no dependence on OTA iteration
- no long-running processes
- no interaction with init or boot scripts
- minimal risk of device instability

In practice, it proved significantly more robust.

---

## Trade-offs

Adopting the screensaver hack introduced limitations:

- images change only when the device enters sleep
- no true time-based scheduling
- no continuous rotation while awake

These limitations were deemed acceptable given the gain in reliability.

---

## Alignment with Project Goals

Despite its simplicity, the screensaver approach still satisfies the core intent of the project:

- displaying curated images
- leveraging the e-ink display as a visual object
- operating silently and unobtrusively
- requiring no ongoing user interaction

The result behaves as an e-ink art frame in all practical terms.

---

## Decision Summary

The transition to the screensaver hack was a pragmatic choice.

It traded architectural ambition for:

- stability
- reproducibility
- ease of use
- long-term maintainability

Given the constraints of the Kindle 4 platform, this was the most effective solution.

---
