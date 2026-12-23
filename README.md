\# SHAKTI-003 UART and SPI Peripheral



\*\*Team:\*\* T06  

\*\*Problem Statement:\*\* PS5 (Part A)  

\*\*Work Area:\*\* UART and SPI  

\*\*Repository:\*\* `shakti003-t06-uart\_spi`



\## 1. Project Overview



This repository contains the development and verification work for the UART and SPI peripheral interfaces of the SHAKTI-003 System-on-Chip (SoC).



The project is part of the SHAKTI-003 internal sprint, where each team is responsible for implementing, testing and integrating an assigned hardware block using Verilog HDL.



Our team is responsible for developing the UART and SPI interfaces, verifying their functionality through simulation, and demonstrating their operation on the VSDSquadron FPGA Mini board and external hardware.



\## 2. Team Members



| Name | Role |

|---|---|

| Arnava Vashishtha | Team Lead |

| Pulkit Chauhan | Team Member |

| Aditya Upadhyay | Team Member |



\## 3. Project Objectives



\- Implement UART communication with both transmission and reception capabilities.

\- Integrate the UART peripheral into the SHAKTI-003 SoC.

\- Verify UART functionality through simulation and hardware testing.

\- Implement an SPI master peripheral.

\- Verify SPI communication using MOSI-to-MISO loopback.

\- Demonstrate SPI communication with an external device.

\- Develop and document firmware drivers for UART and SPI.



\## 4. Peripheral Address Map



| Peripheral | Base Address | End Address | Size | PLIC Interrupt |

|---|---|---|---|---|

| UART | `0x00011300` | `0x0001133F` | 64 bytes | 1 |

| SPI | `0x00020000` | `0x000200FF` | 256 bytes | 2 |



\### Pin Assignments



\*\*UART\*\*

\- TX: PD5

\- RX: PD6



\*\*SPI\*\*

\- NSS: PC1

\- SCK: PC5

\- MOSI: PC6

\- MISO: PC7



\## 5. Development Schedule



| Week | Planned Work |

|---|---|

| Week 0 | Repository setup, tool installation and SHAKTI SoC build |

| Week 1 | UART implementation and simulation |

| Week 2 | UART hardware testing at multiple baud rates |

| Week 3 | SPI master implementation and loopback verification |

| Week 4 | SPI external-device demonstration |

| Week 5 | UART/SPI firmware drivers and final documentation |



\## 6. Repository Structure



\- `verilog/rtl/uart\_spi/` – UART and SPI RTL modules.

\- `verilog/rtl/soc/` – Local SHAKTI SoC copy for testing.

\- `verilog/dv/` – Verification testbenches and simulation files.

\- `verilog/includes/` – RTL file inclusion list.

\- `fpga/uart\_spi/` – FPGA-specific implementation files and reports.

\- `fpga/shakti003\_fpga\_mini.pcf` – Shared FPGA pin configuration.

\- `fw/uart\_spi/` – UART and SPI firmware programs.

\- `docs/uart\_spi/` – Project documentation and weekly reports.



\## 7. Tools and Technologies



The project uses the following tools and technologies:



\- Verilog-2005 – RTL design.

\- Icarus Verilog – Simulation.

\- Yosys – Logic synthesis.

\- nextpnr – FPGA place and route.

\- RISC-V GCC – Firmware compilation.

\- Git and GitHub – Version control and collaboration.

\- VSDSquadron FPGA Mini – Hardware implementation platform.



\## 8. Verification and Testing



The peripherals will be verified through simulation and hardware testing.



Planned verification includes:



\- UART transmit and receive testing.

\- UART echo testing at supported baud rates.

\- SPI master communication.

\- SPI MOSI-to-MISO loopback testing across all four SPI modes.

\- External SPI device testing.

\- Firmware driver verification.



Each testbench will report `PASS` or `FAIL`, and the simulation process must return a non-zero exit status on failure.



\## 9. Project Status



\*\*Current Phase:\*\* Initial repository setup and Week 0 preparation.



Implementation details, simulation results, FPGA utilisation reports, hardware demonstrations and weekly progress will be added as the project advances.



\## 10. Documentation



Detailed technical documentation, port descriptions, register tables, test results and hardware photographs will be maintained in:



`docs/uart\_spi/`



\---



\*\*SH​AKTI-003 | Team T06 | UART and SPI Development\*\*

