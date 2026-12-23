# SHAKTI-003: UART and SPI Peripheral

**Team ID:** T06  
**Problem Statement:** PS5 (Part A)  
**Work Area:** UART and SPI  
**Repository:** `shakti003-t06-uart_spi`

---

## 1. Project Overview

This project focuses on the design, implementation, integration, and verification of UART and SPI peripherals for the SHAKTI-003 RISC-V SoC.

The peripherals will be developed using Verilog HDL and integrated into the SoC using the specified AXI4-Lite interface.

The project includes RTL development, simulation, FPGA implementation, hardware testing, and firmware driver development.

The primary objective is to develop functional and verified UART and SPI peripherals that can communicate with external devices.

## 2. Team Members

| Name | Role |
|---|---|
| Arnava Vashishtha | Team Lead |
| Pulkit Chauhan | Team Member |
| Aditya Upadhyay | Team Member |

## 3. Project Objectives

### UART

- Implement UART transmission and reception.
- Integrate the UART peripheral into the SHAKTI-003 SoC.
- Support configurable baud rates.
- Verify UART functionality through simulation.
- Perform hardware testing using a USB-to-UART adapter.
- Implement and test UART firmware drivers.

### SPI

- Implement an SPI master peripheral.
- Support all four SPI operating modes.
- Verify SPI functionality using MOSI-to-MISO loopback testing.
- Interface with an external SPI device.
- Implement and test SPI firmware drivers.

## 4. Peripheral Address Map

| Peripheral | Base Address | End Address | Size | PLIC Interrupt |
|---|---|---|---|---|
| UART | `0x00011300` | `0x0001133F` | 64 bytes | 1 |
| SPI | `0x00020000` | `0x000200FF` | 256 bytes | 2 |

**Note:** The assigned address mapping and interrupt numbers must be followed exactly.

## 5. Pin Mapping

### UART

| Signal | Assigned Pin |
|---|---|
| TX | PD5 |
| RX | PD6 |

### SPI

| Signal | Assigned Pin |
|---|---|
| NSS | PC1 |
| SCK | PC5 |
| MOSI | PC6 |
| MISO | PC7 |

## 6. Development Timeline

| Week | Planned Work | Expected Deliverable |
|---|---|---|
| Week 0 | Repository setup, tool installation, SHAKTI SoC build and FPGA testing | Repository skeleton and Week 0 documentation |
| Week 1 | UART TX/RX implementation and simulation | UART echo test passing |
| Week 2 | UART FPGA testing and baud-rate verification | Working UART console |
| Week 3 | SPI master implementation and loopback verification | SPI loopback passing in all four modes |
| Week 4 | SPI external-device interfacing | Working SPI hardware demonstration |
| Week 5 | UART and SPI firmware drivers and final documentation | Completed drivers and final submission |

## 7. Repository Structure

```text
shakti003-t06-uart_spi/
│
├── README.md
│
├── verilog/
│   ├── rtl/
│   │   ├── uart_spi/
│   │   └── soc/
│   ├── dv/
│   │   ├── uart_echo/
│   │   └── spi_loop/
│   ├── includes/
│   │   └── includes.rtl.uart_spi
│   └── gl/
│
├── fpga/
│   ├── shakti003_fpga_mini.pcf
│   └── uart_spi/
│
├── fw/
│   └── uart_spi/
│
└── docs/
    └── uart_spi/
        ├── README.md
        └── week0.md
```

### Directory Purpose

- `verilog/rtl/uart_spi/` – UART and SPI synthesizable RTL source files.
- `verilog/rtl/soc/` – Local SoC copy for testing.
- `verilog/dv/uart_echo/` – UART simulation and verification files.
- `verilog/dv/spi_loop/` – SPI loopback simulation and verification files.
- `verilog/includes/` – RTL file inclusion list.
- `verilog/gl/` – Gate-level files, to be populated when applicable.
- `fpga/uart_spi/` – FPGA top-level integration and build files.
- `fw/uart_spi/` – Firmware examples and peripheral drivers.
- `docs/uart_spi/` – Technical documentation and weekly reports.

## 8. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog-2005 | RTL design |
| Icarus Verilog | RTL simulation |
| Yosys | Logic synthesis |
| nextpnr | FPGA place and route |
| RISC-V GCC | Firmware compilation |
| Git | Version control |
| GitHub | Repository hosting |
| SHAKTI-003 FPGA Mini | Hardware implementation and testing |

## 9. Verification Plan

### UART Verification

- Verify UART transmission and reception.
- Perform UART echo testing.
- Test the following baud rates:
  - 9600
  - 19200
  - 38400
  - 57600
  - 115200
- Verify UART operation on the FPGA board.

### SPI Verification

- Verify SPI master operation.
- Perform MOSI-to-MISO loopback testing.
- Test all four SPI modes.
- Interface with an external SPI device.
- Capture and inspect communication waveforms using a logic analyser.

## 10. Design Requirements

The RTL implementation must follow the project specifications:

- Use Verilog-2005 only.
- Follow the assigned standard AXI4-Lite peripheral interface.
- Use a single clock signal named `clk`.
- Use an active-low reset signal named `rst_n`.
- Avoid gated clocks; use enable signals instead.
- Keep FPGA-specific primitives outside the synthesizable RTL directory.
- Follow the assigned module naming convention.
- Keep memory implementation in a separate wrapper module.

**Top-level module name:** `shakti003_uart_spi`

**RTL module prefix:** `shakti003_uart_spi_`

## 11. Submission and Version Control

The repository will be maintained using Git and GitHub.

The following Git tags are required:

- `week0`
- `week1`
- `week2`
- `week3`
- `week4`
- `week5`
- `final`

Weekly submissions must be pushed by Sunday, 23:59.

**Final submission deadline:** 31 January 2027, 23:59.

All required files must follow the official SHAKTI-003 submission format.

## 12. Project Documentation

Detailed technical documentation, weekly progress reports, test results, and hardware photographs will be maintained in:

`docs/uart_spi/`

The technical documentation will include:

- Peripheral functionality
- Standard port list
- Register map
- Verification methodology
- Simulation results
- FPGA implementation results
- Hardware connections and photographs

## 13. Project Status

This repository is intended to contain the RTL design, verification environment, FPGA implementation files, firmware, and documentation for the Team T06 UART and SPI work area.

Progress and completion status will be updated throughout the project.
