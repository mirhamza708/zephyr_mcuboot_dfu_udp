===============================
Zephyr MCUboot + SMP (UDP) DFU
===============================

Overview
========

This example demonstrates a **Zephyr application integrated with MCUboot**
and the **SMP server over UDP** to perform Device Firmware Updates (DFU)
using the network.

The project shows how to:

* Use **MCUboot as a bootloader**
* Perform **DFU over UDP** using the SMP protocol
* Sign application images using an **RSA-2048 key**
* Use **sysbuild** so MCUboot is built automatically with the application
* Fix STM32F746ZG flash partition alignment issues

This example is tested on:

* ``nucleo_f746zg``

---

Key Features
============

* MCUboot integrated via **sysbuild**
* SMP server enabled for **UDP transport**
* RSA-2048 image signing
* Proper flash partition alignment for STM32F746ZG
* Minimal example application

---

Image Signing (RSA-2048)
========================

MCUboot is configured to use an **RSA-2048 key** for image verification.

This means:

* The application must be **signed before flashing**
* Unsigned images will be rejected by MCUboot
* The public key is compiled into MCUboot
* The private key is used during image signing

Sysbuild automatically handles image signing when properly configured.

---

Flash Partition Fix (Important)
================================

The default vendor partition layout for STM32F746ZG does **not align**
with the physical flash sector boundaries.

This causes issues during:

* Image swapping
* Erase operations
* Scratch usage
* DFU updates

To fix this, the flash layout is overridden using a device tree overlay
so that all partitions align correctly with physical flash sectors.

The updated layout:

.. code-block:: dts

    &flash0 {
        partitions {
            /delete-node/ partition@0;
            /delete-node/ partition@20000;
            /delete-node/ partition@60000;
            /delete-node/ partition@80000;
            /delete-node/ partition@a0000;

            boot_partition: partition@0 {
                label = "boot";
                reg = <0x00000000 DT_SIZE_K(128)>;
            };

            slot0_partition: partition@20000 {
                label = "image-0";
                reg = <0x00020000 DT_SIZE_K(128)>;
            };

            slot1_partition: partition@40000 {
                label = "image-1";
                reg = <0x00040000 DT_SIZE_K(256)>;
            };

            scratch_partition: partition@80000 {
                label = "image-scratch";
                reg = <0x00080000 DT_SIZE_K(256)>;
            };

            storage_partition: partition@c0000 {
                label = "storage";
                reg = <0x000c0000 DT_SIZE_K(256)>;
            };
        };
    };

This ensures proper erase alignment and reliable image swapping.

---

Configuration Files
====================

This example includes:

* ``prj.conf`` – Main Zephyr configuration
* ``udp.conf`` – Additional configuration enabling UDP transport for SMP

The UDP configuration is added at build time using:

.. code-block:: bash

    -DEXTRA_CONF_FILE="udp.conf"

---

Building
========

This project uses **sysbuild**, which automatically builds:

* MCUboot
* The application
* Handles signing

Build command:

.. code-block:: bash

    west build -p always -b nucleo_f746zg --sysbuild -DEXTRA_CONF_FILE="udp.conf"

---

Flashing
========

After building:

.. code-block:: bash

    west flash

This flashes both:

* MCUboot (bootloader)
* The signed application image

---

DFU Over UDP
============

Once running, the device:

* Boots through MCUboot
* Starts the SMP server
* Listens for DFU requests over UDP

You can then use a compatible SMP client (such as ``Auterm``)
to upload new firmware images over the network.

---

Project Purpose
===============

This example is intended as a **minimal and practical reference**
for developers who want to:

* Understand how MCUboot integrates with Zephyr
* Enable DFU over UDP
* Use RSA-based image signing
* Fix flash partition alignment on STM32F7 devices
* Use sysbuild for clean multi-image builds

It can be used as a starting point for production DFU-enabled
networked devices.

---
