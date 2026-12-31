
# T03 Single-Wire Debug Protocol

## 1. Purpose

This document specifies the communication protocol for the T03 single-wire debug interface used with the SHAKTI-003 RISC-V processor.

The interface allows an external debug host, such as a Raspberry Pi Pico, to communicate with the FPGA through a single physical data line.

The protocol has three main layers:

1. Single-Wire Physical Layer (PHY)
2. Debug Module Interface (DMI) Bridge
3. RISC-V Debug Module

## 2. Protocol Architecture

| Layer | Responsibility |
|---|---|
| Single-Wire PHY | Transfers requests and responses over one physical signal |
| DMI Bridge | Converts received transactions into DMI operations |
| Debug Module | Performs processor debugging operations |

The external host communicates with the PHY. The PHY transfers transactions to the DMI bridge, which connects to the RISC-V Debug Module.

## 3. Electrical Interface

The single-wire connection uses open-drain signalling.

Requirements:

- The signal must have an external pull-up.
- Devices transmit a LOW level by pulling the line down.
- Devices transmit a HIGH level by releasing the line.
- The FPGA and external host must share a common ground.
- The interface must use 3.3 V-compatible logic.
- The host and target must not actively drive conflicting logic levels.

Only one device should control the line at a time, except during the defined response behaviour.

## 4. Bit Encoding and Timing Reference

The single-wire PHY uses open-drain signalling.

The final bit encoding, frame format, bit rate, sampling point and turnaround timing must be consistent between the external host and FPGA PHY.

The exact timing parameters are pending confirmation against the selected PicoRVD/minichlink-compatible implementation reference.

No unverified timing values are treated as final T03 specifications.

## 5. Transaction Behaviour

The transport layer must support:

- Request transmission from host to target.
- Response transmission from target to host.
- Read and write operations.
- Correct turnaround between host and target.
- Transaction status reporting.
- Busy and error handling.
- Recovery from invalid or incomplete transactions.

The exact frame fields, bit ordering, frame lengths and retry encoding must match the selected compatible single-wire implementation reference.

## 6. DMI Interface

The DMI is the register-oriented interface between the transport layer and the RISC-V Debug Module.

For the RISC-V Debug Specification 0.13.2, the DMI uses register read and write operations.

The standard DMI transaction contains:

- Operation field.
- Register address.
- 32-bit data field.

The bridge must preserve the address, operation, data and response status while transferring transactions.

## 7. DMI Register Map

The following standard Debug Module registers are relevant to the planned T03 debug operations.

| Address | Register | Purpose |
|---|---|---|
| 0x04 | data0 | Abstract command data |
| 0x10 | dmcontrol | Debug Module and hart control |
| 0x11 | dmstatus | Debug Module and hart status |
| 0x16 | abstractcs | Abstract command status |
| 0x17 | command | Execute abstract commands |
| 0x18 | abstractauto | Automatic command execution |
| 0x20 | progbuf0 | Program buffer access |

These are standard register addresses. Actual implementation and support must be confirmed against the selected Debug Module integration.

## 8. Debug Operations

The interface is intended to support the following operations:

1. Connect to the target and access DMI registers.
2. Halt the selected processor hart.
3. Resume processor execution.
4. Read and write debug registers.
5. Access target memory through supported debug mechanisms.
6. Load and execute a program through the debug connection.

Unsupported operations must return the appropriate error status.

## 9. Error and Recovery Behaviour

The implementation must handle:

- Invalid requests.
- Incomplete transactions.
- Busy responses.
- Unsupported DMI operations.
- Invalid register accesses.
- Communication timeouts.

The bridge must not silently convert failed transactions into successful responses.

After an error, the host and target must return to a defined idle state before another transaction begins.

## 10. Verification Requirements

The following tests are required:

| Test | Expected result |
|---|---|
| PHY request transmission | Request reaches the target |
| PHY response reception | Host receives the correct response |
| Read DMI register | Correct register value is returned |
| Write DMI register | Register receives the requested value |
| Invalid request | Error or retry behaviour is correct |
| Busy response | Busy status reaches the host |
| Halt operation | Processor enters debug halt state |
| Resume operation | Processor resumes execution |
| Memory access | Supported memory read/write works |
| Repeated connection | Multiple connection cycles complete successfully |

Simulation results and FPGA test results must be recorded separately.

## 11. References

1. RISC-V Debug Specification Version 0.13.2.
2. PicoRVD single-wire implementation and timing reference.
3. minichlink single-wire host implementation reference.
4. SHAKTI-003 T03 repository documentation.

## 12. Implementation Status

No timing values have been finalized or verified on the FPGA. The final protocol profile must be confirmed between the host and FPGA PHY implementations before physical verification.

The final protocol profile must be confirmed between the host and FPGA PHY implementations before physical verification.

The supported DMI register set must also be checked against the actual Debug Module integration.
