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

```text
Raspberry Pi Pico running PicoRVD, or a compatible debug host
                              │
                              │ single-wire link
                              ▼
                   Single-wire PHY
                              │
                              │ DMI requests and responses
                              ▼
                       DMI bridge
                              │
                              ▼
              RISC-V Debug Module and SHAKTI core
```

The PHY handles the electrical and bit-level link. The DMI bridge transfers
decoded requests and responses between the PHY and the debug module. The
debug module communicates with the processor through the core's debug
interface.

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

## Hardware connection

The external host connects to the FPGA's single-wire debug pin. The line uses
open-drain signaling and a pull-up, with a common ground between the host and
FPGA. Use 3.3 V-compatible logic.

The FPGA pin assignment and connection details are recorded in
[the wiring guide](docs/debug/wiring.md).

## Repository layout

```text
shakti003-t03-debug/
├── verilog/
│   ├── rtl/
│   │   ├── debug/                         # T03 synthesizable RTL
│   │   └── soc/                           # Local FM Kit SoC copy with stubs
│   ├── dv/
│   │   └── debug_<test>/                  # T03 simulation tests
│   ├── includes/
│   │   └── includes.rtl.debug             # T03 RTL source list
│   └── gl/                                # Gate-level netlist area
├── fpga/
│   ├── shakti003_fpga_mini.pcf            # Shared board pin file
│   └── debug/                             # FPGA top, build files and reports
├── fw/
│   ├── common/                            # Common startup and linker support
│   └── debug/                             # T03 firmware and host support
└── docs/
    └── debug/
        ├── README.md                      # Block, interface and register details
        ├── protocol.md                    # Wire protocol and DMI details
        └── wiring.md                      # Confirmed board connections
```

The local SoC copy under `verilog/rtl/soc/` is for testing. FPGA-specific
primitives and board support belong under `fpga/debug/`, not in
`verilog/rtl/debug/`.

## RTL conventions

- Use Verilog-2005.
- Name the top module `shakti003_debug`; prefix other T03 modules with
  `shakti003_debug_`.
- Keep one module per file and match each filename to its module name.
- Use `clk` and active-low `rst_n`, with synchronous reset release.
- Do not use gated clocks; use enable signals.
- Keep FPGA-specific primitives out of portable RTL.
- Put memories in a separate `shakti003_debug_mem` wrapper.
- Do not use synthesizable `initial` blocks except for memory initialization
  inside the memory wrapper.

## Verification

Self-checking testbenches are located under `verilog/dv/debug_<test>/`.
Each test directory contains its testbench, corresponding C test program,
and a Makefile with a `make sim` target.

Each testbench prints `PASS` or `FAIL` as its final line, and `make sim`
returns a non-zero exit status when a test fails. Simulation results and
physical-board results are recorded separately. Physical verification includes
the single-wire waveform and host-to-FPGA behavior.

The debug path is verified for frame transmission and reception, processor
halt and resume, register and memory access, program loading, and repeated
connection cycles.

## Documentation

- [Protocol and DMI guide](docs/debug/protocol.md)
- [Board wiring guide](docs/debug/wiring.md)
- [Block interface, register table, and verification results](docs/debug/README.md)
