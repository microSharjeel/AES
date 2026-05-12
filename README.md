# ASIC Design of AES Rijndael

This project implements the Advanced Encryption Standard (AES) in a dedicated ASIC, capable of encrypting or decrypting 128 bits of data. It was designed entirely from scratch without the use of any external IP or licensed modules. The primary defining feature of this core is the integration of both Avalon-MM and AXI-4 Lite slave interfaces within a single processor, which can be toggled at runtime.

The system was fully verified using UVM and taken through a complete RTL-to-GDSII Physical Design flow.

![System Architecture](Docs/architecture.jpg)

*Figure: Top Level Architecture integrating the Cipher Unit, Mode Selection Unit, and Communication Interfaces.*

## Core Features

* **Multi-Mode Support:** Implements all 5 FIPS 197 approved modes of operation: ECB, CBC, CFB, OFB, and CTR.
* **Flexible Key Lengths:** Supports 128-bit, 192-bit, and 256-bit keys for both encryption and decryption.
* **Dual Standardized Interfaces:** Features natively unrolled support for AXI4-Lite and Avalon-MM communication buses, decoupling the cryptographic engine's handshaking from the host CPU.
* **Low Power Architecture:** Utilizes aggressive dynamic power management and clock-gating techniques; the cryptographic datapath remains un-clocked until a transaction is requested.

## Physical Design (PD) Specifications

Physical implementation of the AES accelerator was carried out using Cadence Innovus.

* **Technology Node:** TSMC 65nm Low Power (LP).
* **Operational Frequency:** Achieved timing closure at 50 MHz.
* **Power Consumption:** Total power consumption of 27.43 mW (vectorless static power analysis with a 0.2 activity factor).
* **Silicon Area:** Core area of 168,221 μm² with an extremely high core utilization density of 97.360%.

![Physical Design Layout](Docs/pd_layout.png)

*Figure: Final routed Physical Design Layout in TSMC 65nm LP.*

## Directory Structure

* **[RTL](RTL)**: Contains all SystemVerilog RTL files, control units, and sub-module testbenches. Includes three example plaintext `.mem` files.
* **[UVM](UVM)**: Contains the Universal Verification Methodology testbench architecture (Sequencers, Drivers, Monitors, Scoreboards) used for functional verification. 
* **[PD](PD)**: Contains the Cadence Innovus reports, constraints, and layout data. (Note: Extracted from a 3-part 7z split archive).
* **[raw_vivado_2018.2_project.zip](raw_vivado_2018.2_project.zip)**: Archived Vivado 2018.2 project used for initial RTL development and simulation.

## Dependencies & Execution

### RTL Testbench
The file handles for each `.mem` file in test (1) of `top_tb.sv` must be updated to match the local directory paths on your device.

### UVM Verification
Verification was performed using Synopsys VCS 2025.06 on EDA Playground. The `design.sv` and `testbench.sv` files must be pasted into their respective windows, with UVM files mapped to the left panel and RTL files to the right.

**EDA Playground Run Options:**
`+UVM_TESTNAME=all_tests +UVM_VERBOSITY=UVM_MEDIUM`

**Compile Options (reference.c testbenches):**
`-timescale=1ns/1ns +vcs+flush+all -sverilog -CFLAGS "-DVCS" reference.c`

**Compile Options (standard testbenches):**
`-timescale=1ns/1ns +vcs+flush+all +warn=all -sverilog`

## Authors
* Muhammad Dawood Arslan
* Abdullah Awais
* Ahmad Abdullah
