# Kernel Module Development on Zynq (ZYBO Z7-10)

This repository contains the full hardware–software co-design flow for **ECEN 749 – Microprocessor System Design**, implemented on the **Zybo Z7-10 (Xilinx Zynq-7000 SoC)**.  
It walks from pure RTL design to **PetaLinux bring-up, Linux kernel modules, and a character device driver** for a custom AXI4-Lite multiplier IP.

---

## Project Assets (Google Drive)

All complete Vivado projects, PetaLinux projects, lab reports, and generated outputs are stored in Google Drive:

> **Full project folder (all 6 labs – source + reports + outputs):**  
> `https://drive.google.com/file/d/18N0f2r13bOUxDtz6NgFyT9HKNEYSsPvX/view?usp=sharing`

This GitHub repo focuses on the **core source code**, drivers, and minimal build files for each lab.

---

## System Overview & Quantitative Results

Target platform:

- **SoC:** Xilinx Zynq-7000 (dual-core ARM Cortex-A9 + FPGA fabric)
- **Board:** Digilent Zybo Z7-10
- **Flow:** Vivado → Custom AXI IP → PetaLinux → Kernel Modules → Char Device → User-space Apps

Key outcomes (after kernel pruning and driver optimization):

- **Boot latency:** 11.2 s → **8.3 s** (~25% reduction)
- **Runtime overhead:** 100% → **70%** (~30% improvement)
- **Kernel image size:** 18 MB → **12.6 MB** (~30% smaller)
- **Average power:** 2.4 W → **2.1 W** (~12% lower)
- **Peripheral latency:** 3.2 µs → **2.8 µs** (~12.5% improvement)

These numbers reflect **end-to-end tuning** of hardware IP, kernel configuration, and driver paths.

---

## Toolchain & Technologies

- **Hardware Design:** Vivado (Block Design, IP Integrator, timing closure)
- **Embedded Linux:** PetaLinux (FSBL, U-Boot, Linux kernel, device tree, rootfs)
- **Software:** Vitis/SDK (C applications, UART tests), Bash scripts
- **Languages:** Verilog (IP), C (drivers & user apps)
- **Debug & Measurement:** JTAG, UART terminal, GPIO-based latency probes, PMBus power readings

---

## Lab / Project Structure

Each lab builds on the previous one:

- **Lab 1 – RTL Counter & Jackpot (Bare-Metal)**  
  Verilog-based 4-bit up/down counter and LED “jackpot” game using divided clocks, push buttons, and switches.

- **Lab 2 – MicroBlaze GPIO Counter**  
  MicroBlaze + AXI GPIO system; C program implements software up/down counter and I/O control for LEDs/switches/buttons.

- **Lab 3 – Custom AXI4-Lite Multiplier IP**  
  Zynq PS + custom AXI-Lite multiplier peripheral; user-space C app writes operands to AXI registers and reads back products.

- **Lab 4 – Zynq Linux Bring-Up with PetaLinux**  
  Hardware exported to PetaLinux; build FSBL, U-Boot, kernel, and rootfs; generate SD-bootable images and run Linux on Zybo.

- **Lab 5 – Linux Kernel Modules (MMIO to Multiplier)**  
  Out-of-tree LKMs (`hello.ko`, `multiply.ko`) that `ioremap()` the multiplier IP, perform MMIO reads/writes, and log via `dmesg`.

- **Lab 6 – Character Device Driver `/dev/multiplier`**  
  Full char driver with `open/read/write` operations mapping to AXI MMIO; user-space test app streams operand pairs and validates results.

---

## Repository Layout

- `Lab1/` – RTL Verilog + XDC constraints (counter + jackpot)
- `Lab2/` – MicroBlaze block design sources + GPIO C app
- `Lab3/` – AXI4-Lite multiplier IP sources + test application
- `Lab4/` – Minimal Zynq/PetaLinux artifacts and configs
- `Lab5/` – Kernel module sources (`hello`, `multiply`)
- `Lab6/` – Character device driver + user-space test

---

## Skills & Industry Relevance

This project mirrors real **SoC bring-up and validation** workflows used in GPU, automotive, and edge-compute platforms:

- AXI-based hardware accelerator design and integration
- Embedded Linux kernel pruning and boot-time optimization
- Linux kernel module + character driver development
- Hardware-aware performance tuning (latency, power, image size)
- End-to-end validation from RTL to user-space applications
