# Introduction

Welcome to the final-project-Holmberg18 wiki!

## Goal

To successfully port an existing character driver and application from QEMU to a physical Raspberry Pi Model B, demonstrating the complete embedded software lifecycle from build to deployment.

## Motivation

To gain hands-on experience with cross-compilation, hardware debugging, and integrating custom code into a production-style embedded Linux image.

# Diagram

<img width="2284" height="3444" alt="image" src="https://github.com/user-attachments/assets/9a8dae25-d860-436a-b11e-4dc9899df9c1" />

## Diagram Overview

1. _Host Computer_: The development machine where the custom Buildroot image is cross-compiled. The final image generated is written to a SD card for booting the Raspberry Pi. During development, the `scp` command will be used to quickly transfer updated application and driver changes for fast and iterative development and boosting the speed of the test cycle.

2. _Raspberry Pi_ (Target Hardware): The Pi boots the custom Linux image built by Buildroot. The image will contain two key custom components:
   - Linux Kernel Module (`aesdchar.ko`): The character driver from previous assignments, loaded into the kernel. From there, it will create the device node: `/dev/aesdcar`
   - Userspace Application (`aesd-app`): The application that interacts with the driver by reading from and writing to the `/dev/aesdchar` device node.

3. _Data Flow_: The primary interaction of the project is the **read/write** communication between the user application and the driver via the `dev/aesdchar` interface.

Overall, the diagram shows a self-contained project that meets all requirements for programming a Linux image, character driver, and application on real world hardware.

# Target Build System

We will be using Buildroot for a fast, simple solo project to be tested on a mature product.

# Hardware Platform

Raspberry Pi Model B 4GB is the chosen target hardware given its robust documentation and support supporting Linux images and Buildroot implementations.

# Open Source Projects

None specified beyond the base Buildroot packages and the Linux kernel

# Previous Content

Rather from building from scratch, I'll use a character driver and existing userspace application from previous assignments.

# Course Content

The project will encompass building a Linux image with Buildroot, developing out-of-tree kernel modules and physical hardware deployment instead of QEMU emulation.

# New Content

Since we are using real hardware, debugging will be specific for that domain including unique deployment strategies (i.e. `scp`) to save reflashing the SD card every application or driver change.

# Source Code Organization

   - This repository will hold the Buildroot configuration and project wiki.
   - The character driver and application code will be stored in the existing `assignments-3-and-later-Holmberg18` repository and referenced by url and git commit hash and integrated into the Buildroot image via a custom package.

# Schedule Page

https://github.com/users/Holmberg18/projects/4/views/1