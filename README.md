# k-mouse-ps2
A minimal, robust PS/2 mouse driver written in C for x86 kernels.

## Overview
k-mouse-ps2 provides the necessary primitives to initialize the PS/2 mouse controller and decode standard 3-byte movement packets. It is designed to be easily integrated into existing kernel projects by providing direct port I/O access and packet structure definition.

## Features
Zero-Dependency: Uses standard inline assembly for port I/O.

State-Aware: Includes wait routines for reliable controller communication.

Packet Decoding: Logic for signed-integer translation of relative mouse coordinates.

# Usage
Include mouse.h in your kernel input subsystem.

Call mouse_init() during your system boot/initialization phase.

In your interrupt handler, collect the 3 bytes from the data port (0x60) and pass them to mouse_decode().

example kernel: https://github.com/larprxlokm/example-kernel-doesnt-boot-
