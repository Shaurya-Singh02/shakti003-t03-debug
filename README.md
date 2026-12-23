# SHAKTI-003 T03 — Single-Wire Debug

**Repository:** `shakti003-t03-debug`  
**Team:** T03  
**Problem statement:** PS3 — Single-Wire Debug  
**SoC slot:** `debug`  
**Target platform:** VSDSquadron FPGA Mini (FM), Lattice iCE40UP5K-SG48

## Overview

T03 provides a single-wire debug interface for the SHAKTI-003 RISC-V
processor. An external debug host communicates with the processor through a
single physical data line. The interface transfers debug requests through
the RISC-V Debug Module Interface (DMI), allowing the host to control and
inspect the processor.

The design consists of a single-wire physical interface (PHY), a DMI bridge,
and the connections to the RISC-V Debug Module and SHAKTI core.

## Capabilities

The T03 debug path provides:

- Open-drain single-wire communication with a pull-up.
- Reception and transmission of debug frames.
- DMI access to the RISC-V Debug Module.
- Processor halt, resume, and register access.
- Memory access and program loading through the debug connection.
- Simulation with a host model and physical connection to an external host.

The single-wire protocol and supported DMI register subset are documented in
[the protocol guide](docs/debug/protocol.md).
## Architecture

```mermaid
flowchart LR
    PC[Host computer] <-->|USB| Pico[Raspberry Pi Pico]
    Pico <-->|SWIO| PHY[Single-wire PHY]
    PHY <-->|Register transactions| Bridge[DMI bridge]
    Bridge <-->|DMI| DM[RISC-V debug module]
    DM <-->|Hart debug interface| Core[SHAKTI core]
```

The Pico sends register requests over single-wire I/O (SWIO). The FPGA physical layer (PHY) receives the pulse-encoded frames. A DMI bridge translates each request into a transaction for `mkriscvDebug013`, the RISC-V Debug 0.13 module. The debug module controls the hart, which is the processor core as seen by the debugger. For a wire read, the FPGA returns data over the same SWIO signal in slots initiated by the Pico.

The transport follows the PicoRVD framing and timing reference. The T03 host sequences target the SHAKTI debug module and system memory map. The [protocol specification](docs/debug/protocol.md) defines bit encoding, timing, request and response fields, DMI registers, and operation sequences.

## SoC integration

The T03 top-level module is `shakti003_debug`. The sprint address map assigns
the debug module this SoC address range:

| Item | Value |
| --- | --- |
| Base address | `0x0000_0010` |
| End address | `0x0000_001F` |
| Size | 16 bytes |
| Owner | T03 |

The address range is a SoC address-map allocation. It is separate from the
single-wire physical connection.

T03 adds the single-wire pin and DMI port to the core. This is a core debug
integration; it does not use the standard AXI4-Lite peripheral port list
specified for T02 and T04–T08.


## Debug operations

| Operation | Purpose |
| --- | --- |
| Connect | Activate the debug module and read its status |
| Halt and resume | Pause execution, inspect the hart, and continue execution |
| Register access | Read general-purpose registers through RISC-V abstract commands |
| Memory access | Read and write aligned words through System Bus Access |
| Program load and run | Write an image to RAM, verify the contents, set the entry address, and resume the hart |

The T03 top-level module is `shakti003_debug`. The project address map allocates `0x0000_0010` through `0x0000_001F` to the debug block. The DMI register addresses belong to a separate address space. Signal conventions and core interface boundaries are described in the [RTL interface contract](docs/debug/RTL_INTERFACE_SPEC.md).

## Hardware setup

| Component | Role |
| --- | --- |
| VSDSquadron FPGA Mini | Runs the SHAKTI SoC and the T03 debug transport |
| Raspberry Pi Pico | Connects to the computer over USB and exchanges SWIO transactions with the FPGA |
| 4.7 kΩ pull-up | Establishes the idle high level on the open-drain SWIO line |
| 8-channel, 24 MHz USB logic analyzer | Captures request and response pulses on SWIO |
| USB-to-UART adapter | Displays text emitted by SHAKTI firmware through its separate UART console |

The T03 wiring assignment places SWIO on **board pin 19**. Pin 15 (`PD1`) is the internal designation in the project address map. The Pico and FPGA share a ground. The logic analyzer connects to the computer over USB and observes the same SWIO line through one probe and the shared ground. The [wiring guide](docs/debug/wiring.md) explains the pin numbering, electrical interface, and signal capture setup.

## Repository layout

| Path | Contents |
| --- | --- |
| `verilog/rtl/debug/` | Portable Verilog-2005 RTL for the PHY and debug bridge |
| `verilog/dv/debug_<test>/` | Simulation testbenches, firmware inputs where applicable, and `make sim` targets |
| `verilog/includes/includes.rtl.debug` | Debug RTL source list with one path per line |
| `verilog/rtl/soc/` | Shared SoC sources used for local integration |
| `verilog/gl/` | Gate-level netlists supplied through the project synthesis flow |
| `fpga/debug/` | FPGA top, build files, and utilization and timing reports |
| `fpga/shakti003_fpga_mini.pcf` | Shared FPGA Mini reference constraints |
| `fw/debug/host/` | Pico host sources |
| `fw/debug/` | SHAKTI demonstration and test firmware |
| `fw/common/` | Shared firmware startup and linker support |
| [`docs/debug/`](docs/debug/) | Block documentation and verification references |

## Toolchain and verification

| Tool | Role |
| --- | --- |
| GNU Make | Runs repository build and simulation targets |
| Icarus Verilog | Compiles and runs RTL simulations |
| RISC-V GCC | Builds SHAKTI firmware for simulation and board demonstrations |
| Yosys and nextpnr | Synthesize the FPGA design and produce placement, routing, utilization, and timing results |

Each test directory exposes `make sim`. The PHY and core simulation target paths follow this layout.

```bash
make -C verilog/dv/debug_phy sim
make -C verilog/dv/debug_halt sim
```

| Verification stage | Acceptance criterion |
| --- | --- |
| PHY simulation | Requests and responses complete a round trip at the reference timing, with the correct address, payload, and bit order |
| Core debug simulation | The hart halts and resumes, and an abstract register read returns the expected value |
| FPGA build | The integrated design fits the FPGA Mini and meets the build timing constraints |
| FPGA demonstration | The host halts and resumes the hart, reads and writes RAM, and loads and runs a test program |
| Connection reliability | 100 connection cycles complete without failure |

Simulation results end with `PASS` or `FAIL`, and failed runs return a nonzero exit status. Hardware evidence includes the FPGA utilization and timing reports, a labeled SWIO waveform, the wiring photograph, and the demonstration results. Detailed test inputs and expected outcomes are listed in the [protocol test plan](docs/debug/protocol.md#test-plan).

## Documentation

| Document | Coverage |
| --- | --- |
| [Debug block overview](docs/debug/README.md) | Architecture, address allocation, and integration scope |
| [Protocol specification](docs/debug/protocol.md) | Frame format, timing, DMI registers, host transactions, and test plan |
| [FPGA wiring and signal capture](docs/debug/wiring.md) | Board connections, logic analyzer, and UART console |
| [RTL interface contract](docs/debug/RTL_INTERFACE_SPEC.md) | Module boundaries and integration conventions |
| [Team workflow](docs/debug/TEAM_WORKFLOW.md) | Repository ownership, review, and verification evidence |
