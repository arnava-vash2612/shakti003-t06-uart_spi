
# SHAKTI-003 – Team T06
## Week 0 Progress Report

**Team:** T06  
**Problem Statement:** PS5 (Part A)  
**Work Area:** UART and SPI  
**Team Lead:** Arnava Vashishtha  
**Team Members:** Pulkit Chauhan, Aditya Upadhyay  
**Reporting Period:** 21–27 December 2026

---

## 1. Development Environment

The development environment was configured on Windows using PowerShell and the OSS CAD Suite.

### Installed Tools

| Tool | Version / Status |
|---|---|
| Git | 2.55.0.windows.3 |
| Icarus Verilog | 12.0 |
| Yosys | Installed (OSS CAD Suite) |
| nextpnr-ice40 | Installed (OSS CAD Suite) |
| OSS CAD Suite | Configured |
| RISC-V GCC | 15.2.0 |
| GNU Make | 4.4.1 |
| Python | 3.12.10 |
| PuTTY | Installed |

The following RISC-V compiler utilities were verified:

- `riscv-none-elf-gcc`
- `riscv-none-elf-objdump`
- `riscv-none-elf-size`

The tools were checked through PowerShell, and the compiler successfully reported the `riscv-none-elf` target architecture.

## 2. SHAKTI SoC Hardware Build

The official SHAKTI VSDSquadron source package was extracted and inspected.

**Source directory:**

`E:\FPGA\shakti_vsdfpga-main`

**Build directory:**

`E:\FPGA\shakti_vsdfpga-main\fm_kit`

The hardware build was performed using:

```bash
make hardware
```

The build completed successfully, generating the FPGA design files through synthesis and place-and-route.

### FPGA Build Results

| Parameter | Result |
|---|---:|
| FPGA Device | iCE40UP5K |
| Package | SG48 |
| Logic Cell Utilisation | 4371 / 5280 |
| Logic Utilisation | 82% |
| RAM Utilisation | 20 / 30 |
| Maximum Core Clock Frequency | 13.85 MHz |
| Required Clock Frequency | 12 MHz |
| Timing Status | PASS |

The design successfully met the required 12 MHz clock target.

### Generated Hardware Files

The build generated the following files:

- `build/base.asc`
- `build/pnr.log`
- `build/synth.log`
- `build/vsd_shakti_top.json`
- `build/seed.mem`

The synthesis and place-and-route reports were copied into the team repository:

- `docs/uart_spi/synth.log`
- `docs/uart_spi/pnr.log`

## 3. RISC-V Firmware Compilation

The RISC-V GCC toolchain was configured using the compiler prefix:

`riscv-none-elf-`

The firmware compilation was performed using:

```bash
make app CROSS=riscv-none-elf- APP=firmware/main.c
```

The compilation completed successfully.

### Firmware Validation Results

- ISA validation passed for RV32I.
- Word-only load restrictions were satisfied.
- ELF executable generated successfully.
- Disassembly generated successfully.
- Firmware memory image generated successfully.

### Generated Firmware Files

| File | Status |
|---|---|
| `build/app.elf` | Generated |
| `build/app.dis` | Generated |
| `build/app.mem` | Generated |

### Firmware Size

| Section | Size (bytes) |
|---|---:|
| Text | 1400 |
| Data | 0 |
| BSS | 0 |
| Total | 1400 |

The generated memory image contains 2048 words.

## 4. Repository Setup and Documentation

The GitHub repository was created with the required Team 06 naming convention.

**Repository:** `shakti003-t06-uart_spi`

The team members and VSD collaborator were added to the repository.

The required directory structure was created, including:

- `verilog/rtl/uart_spi/`
- `verilog/rtl/soc/`
- `verilog/dv/uart_echo/`
- `verilog/dv/spi_loop/`
- `verilog/includes/`
- `verilog/gl/`
- `fpga/uart_spi/`
- `fw/uart_spi/`
- `docs/uart_spi/`

The FPGA pin constraint file was copied from the supplied FM Kit source package without modifying its contents.

**Repository destination:**

`fpga/shakti003_fpga_mini.pcf`

The repository was updated with the Week 0 build reports and the FPGA constraint file. These changes were committed and pushed to the `main` branch.

## 5. FPGA Programming and Hardware Testing

The physical VSDSquadron FPGA Mini board has not yet been received.

Therefore, physical hardware testing remains pending.

The following activities will be performed once the board becomes available:

1. Flash the generated FPGA design.
2. Connect the 3.3 V-compatible USB-UART adapter.
3. Verify the expected serial output at 115200 baud.
4. Capture a photograph of the board running successfully.
5. Verify independent build and programming by all three team members.

The successful synthesis and place-and-route results should not be confused with physical FPGA programming or hardware verification.

## 6. Remaining Week 0 Activities

| Activity | Status |
|---|---|
| Development environment setup | Completed |
| SHAKTI SoC hardware build | Completed |
| FPGA synthesis and place-and-route | Completed |
| RISC-V firmware compilation | Completed |
| Repository and folder structure setup | Completed |
| Add FPGA PCF file | Completed |
| Upload build reports | Completed |
| Physical FPGA programming | Pending board |
| USB-UART serial verification | Pending board |
| Board-running photograph | Pending board |
| Independent build and flash verification by all members | Pending board |
| Final Week 0 acceptance and Git tag | Pending |

## 7. Conclusion

The Team T06 development environment has been successfully configured. The SHAKTI SoC hardware design completed synthesis and place-and-route successfully, achieving a maximum core clock frequency of 13.85 MHz and meeting the required 12 MHz target.

The RISC-V firmware was also compiled successfully, passed the RV32I ISA validation, and generated the required ELF executable, disassembly, and memory image.

The GitHub repository has been established with the required directory structure. The FPGA pin constraint file and build reports have also been added and pushed.

Physical FPGA programming, USB-UART verification, and independent hardware validation remain pending until the FPGA boards become available.

**Current status:** Software environment, hardware build, firmware compilation, and repository preparation completed. Physical hardware validation pending.
