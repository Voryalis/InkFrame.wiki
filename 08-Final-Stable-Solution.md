This page documents the final configuration used to repurpose the Kindle 4 as a stable e-ink art frame, based on the screensaver hack.

The focus of this solution is reliability, minimal system interaction, and long-term unattended operation.

---

## Overview

The final setup replaces the Kindle’s default screensavers with custom images.  
Image rotation is handled entirely by the firmware’s existing sleep/wake behavior.

No background processes, boot scripts, or system-level services are required.

---

## Installation Summary

The stable solution consists of:

- installing the screensaver hack once via a signed update package
- placing images on the user-visible partition
- configuring optional behavior using marker files

After installation, no further system modification is necessary.

---

## Directory Layout

The screensaver hack exposes a dedicated directory on the user partition:

- `/linkss/screensavers/`

Custom images placed in this directory are used in place of the default Kindle screensavers.

Images are read directly from user storage, avoiding interaction with the root filesystem.

---

## Image Requirements

Images were prepared with the following constraints:

- resolution: 600×800 (native screen size)
- grayscale
- PNG format preferred
- correct orientation for portrait display

These constraints ensure optimal contrast and avoid scaling artifacts.

---

## Rotation Behavior

Image rotation is controlled by the screensaver hack using marker files placed in `/linkss/`:

- `shuffle`  
  Enables non-repeating rotation through available images.

- `random`  
  Enables fully random selection, allowing repeats.

Only one mode is required; `shuffle` was preferred for predictable cycling.

---

## Applying Changes

After adding or modifying images or marker files, a refresh is required:

- an empty `reboot` file is placed in `/linkss/`
- the device is restarted
- the `reboot` file is removed

This forces the screensaver system to reload configuration and image lists.

---

## Operational Characteristics

In daily use, the device behaves as follows:

- entering sleep displays a custom image
- each sleep cycle advances the image selection
- no UI overlays or controls are visible
- power consumption remains minimal

The Kindle can remain plugged in or run for extended periods on battery.

---

## Stability Assessment

Compared to all previous approaches tested, this configuration demonstrated:

- consistent behavior across reboots
- no dependency on OTA iteration
- no interaction with fragile system components
- near-zero maintenance overhead

It represents the most robust solution achievable on this hardware.

---

## Limitations

The final solution intentionally accepts several constraints:

- image changes are tied to sleep events
- no time-of-day awareness
- no continuous slideshow while awake

These trade-offs were accepted in favor of stability and simplicity.

---

## Result

The Kindle functions reliably as a minimalist e-ink art frame.

While less ambitious than the original InkFrame autostart design, this solution meets the core goal of repurposing the device into a static visual object with minimal friction.

---