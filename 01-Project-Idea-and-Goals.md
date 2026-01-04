# Overview

This project started as an experiment:
Can a Kindle 4 (Non-Touch, D01100) be repurposed into a minimal, distraction-free e-ink art frame?

The Kindle 4 has:

* a beautiful e-ink display
* extremely low power consumption
* but very limited and outdated software

Rather than using it as an e-reader, the goal was to turn it into a static, always-on visual object — something closer to a digital picture frame or gallery piece than a consumer device.

---

## Initial Goals

* The original idea (“InkFrame”) aimed for the following:
* Display only custom images (no generation, no UI)
* Use the full Kindle 4 screen (600×800)
* Rotate images automatically
* Ideally be time-aware (morning / day / night moods)
* Autostart on boot
* Require no interaction once installed
* Avoid UI overlays, menus, or launchers
* Be reproducible and documentable (GitHub-friendly)

In short:
> Turn the Kindle into a silent, living artwork.

---

## Constraints (Known from the Start)

Before writing any code, a few hard constraints were clear:
* Kindle 4 firmware is old and fragile
* Tooling is Linux-centric, but the build environment here was Windows
* Amazon’s update system is strict and inconsistent
* Documentation is fragmented across old forum posts
* Many community tools assume additional helpers (KUAL, MRPI, Launchpad)
This meant that trial, error, and documentation were unavoidable parts of the process.

---

# Current Status

* The Kindle is fully jailbroken
* Custom images display reliably using the screensaver hack
* The device functions as a stable e-ink art frame
* The original InkFrame autostart approach is archived and documented
Both approaches are preserved in this repository:
* Screensaver hack → recommended, stable
* InkFrame autostart → advanced, experimental, archived