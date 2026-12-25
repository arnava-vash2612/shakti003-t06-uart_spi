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

The development environment was configured on Windows using Antigravity and PowerShell.

### Installed Tools

| Tool | Version / Status |
|---|---|
| Git | 2.55.0.windows.3 |
| Icarus Verilog | 12.0 |
| Yosys | Installed |
| nextpnr-ice40 | Installed |
| OSS CAD Suite | Configured |
| RISC-V GCC | 15.2.0 |
| GNU Make | 4.4.1 |
| Python | 3.12.10 |
| PuTTY | Installed |

The RISC-V compiler utilities were verified:
- riscv-none-elf-gcc
- riscv-none-elf-objdump
- riscv-none-elf-size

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

The build completed successfully and generated the FPGA design files.

### FPGA Build Results

| Parameter | Result |
|---|---|
| FPGA Device | iCE40UP5K |
| Package | SG48 |
| Logic Cell Utilisation | 4371 / 5280 |
| Logic Utilisation | 82% |
| RAM Utilisation | 20 / 30 |
| Maximum Core Clock Frequency | 13.85 MHz |
| Required Clock Frequency | 12 MHz |
| Timing Status | PASS |

### Generated Hardware Files

- `build/base.asc`
- `build/pnr.log`
- `build/synth.log`
- `build/vsd_shakti_top.json`
- `build/seed.mem`

## 3. RISC-V Firmware Compilation

The RISC-V GCC toolchain was configured using the compiler prefix:

`riscv-none-elf-`

The firmware was compiled using:

```bash
make app CROSS=riscv-none-elf- APP=firmware/main.c
```

The compilation completed successfully.

### Firmware Validation Results

- ISA check passed: RV32I, word-only loads.
- ELF executable generated successfully.
- Disassembly generated successfully.
- Firmware memory image generated successfully.

### Generated Firmware Files

| File | Status |
|---|---|
| `build/app.elf` | Generated |
| `build/app.dis` | Generated |
| `build/app.mem` | Generated |

Firmware size reported by the compiler:

| Section | Size (bytes) |
|---|---:|
| Text | 1400 |
| Data | 0 |
| BSS | 0 |
| Total | 1400 |

The generated memory image contains 2048 words.

## 4. FPGA Programming and Hardware Testing

The physical VSDSquadron FPGA Mini board has not yet been received.

Therefore, the following activities remain pending:

- Flashing the FPGA design.
- Connecting the USB-UART adapter.
- Verifying the expected serial output at 115200 baud.
- Capturing a photograph of the running board.
- Independent build and flash verification by all team members.

These tests will be completed once the hardware is available.

## 5. Pending Week 0 Activities

- Complete FPGA programming and UART testing.
- Verify the build independently on each team member's board.
- Complete hardware component arrangements.
- Capture the required board photograph.
- Finalise Week 0 documentation and utilisation evidence.
- Push the required deliverables to the Team 06 GitHub repository.
- Create and push the `week0` Git tag after acceptance requirements are satisfied.

## 6. Conclusion

The development environment has been configured successfully. The SHAKTI SoC hardware build passed synthesis and place-and-route checks, meeting the required 12 MHz clock target.

The RISC-V firmware was also compiled successfully, passed the RV32I ISA validation, and generated the required ELF, disassembly, and memory image files.

Physical FPGA programming and UART verification remain pending until the board is available.
