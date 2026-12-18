# T03 Single-Wire Debug Protocol

## Purpose

The single-wire transport carries debug transactions. The Debug Module Interface (DMI) is the register-oriented interface between the transport and the core debug module. These are separate layers and address spaces.

## Protocol layers

| Layer | Responsibility | T03 boundary |
| --- | --- | --- |
| Single-wire transport | Serializes host/target requests and responses over one signal | T03 PHY and host model |
| DMI | Reads/writes debug-module registers and reports transaction status | T03 bridge to the core debug module |
| Debug module/core | Executes debug operations such as halt, resume, and abstract commands | `mkriscvDebug013` integration |

## Standards and implementation reference

- The core debug interface follows RISC-V Debug Specification 0.13, including DMI and abstract commands. The [0.13.2 release](https://github.com/riscv/riscv-debug-spec/tree/release) is the public reference.
- PicoRVD/minichlink is the single-wire implementation reference. Wire encoding, timing, and host behavior are tied to the exact compatible reference revision used for the implementation.

## Transaction behavior

The transport must support request and response transfer, including the status and retry/error behavior required by the selected reference. The bridge must preserve DMI operation, address, data, and response status when translating between the wire PHY and the core interface. Reset and busy behavior must be defined consistently at both boundaries.

Bit positions, frame lengths, sampling edge, bit rate, turnaround interval, and retry encoding are implementation-specific. They are defined by the compatible PicoRVD/minichlink revision used by the PHY and host model.

## DMI and debug operations

The core-side implementation follows the `mkriscvDebug013` DMI contract and RISC-V Debug Specification 0.13 behavior. Verification covers:

1. Connect to the target and read/write the required DMI registers.
2. Halt and resume the hart.
3. Read a general-purpose register through the debug module.
4. Read and write target memory through the host path.
5. Load and run a program through the debug connection.

DMI register addresses, supported abstract-command encodings, access widths, and unsupported-operation responses are defined by the selected core implementation. The system address allocation in [README.md](README.md) is not a DMI register map.

## Timing and electrical behavior

The wire is a single open-drain signal. The PHY and host model use matching idle level, pull-up, drive-low/release behavior, sampling point, bit rate, and turnaround parameters as defined by the compatible implementation reference and board electrical requirements.

| Parameter | Authority |
| --- | --- |
| Wire encoding and frame format | Compatible PicoRVD/minichlink implementation revision |
| Target bit rate and tolerance | PHY/host configuration and selected implementation reference |
| Sampling/launch timing | Selected implementation reference |
| Turnaround and response timing | Selected implementation reference |
| Pull-up and I/O voltage | FPGA board and host-adapter electrical specifications |

## Verification requirements

- PHY testbench host model exchanges both request and response frames.
- Frame round trips pass at the target bit rate with timing boundary cases.
- Invalid or incomplete requests recover without corrupting the next transaction.
- DMI busy/error responses propagate correctly to the host.
- Halt, resume, register read, memory read/write, and program load are exercised end to end.
- Repeated connect cycles complete without failure.

Reproducible PHY verification identifies the source revision and configured wire values. Test records identify the test name, command, and result.
