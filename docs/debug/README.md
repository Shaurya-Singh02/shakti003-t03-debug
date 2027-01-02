# T03 Single-Wire Debug

The SHAKTI003 T03 debug design connects a host to the SHAKTI core over a single bidirectional signal. The single-wire physical layer (PHY) exchanges requests and responses with the host. The bridge translates those transactions to and from the RISC-V Debug Module Interface (DMI) exposed by `mkriscvDebug013`.

## Architecture

| Component | Responsibility |
| --- | --- |
| Debug host | Issues debug transactions and interprets target responses |
| Single-wire PHY | Transfers requests and responses over the open-drain signal |
| DMI bridge | Maps transport transactions to debug-module register accesses |
| RISC-V debug module | Services debug operations for the SHAKTI hart |

The design scope includes halt and resume, register access, memory read and write, and program loading through the debug link. The [protocol guide](protocol.md) describes the transaction flow. The [RTL interface contract](RTL_INTERFACE_SPEC.md) describes the boundaries between components.

## System address allocation

| Item | Allocation |
| --- | --- |
| Top-level module | `shakti003_debug` |
| System address range | `0x0000_0010` through `0x0000_001F` |
| Allocation size | 16 bytes |
| Owner | T03 |

The system address range is separate from the DMI register address space used by debug transactions.

## DMI register map

| Register | Full DMI address | Width | Access | Reset value | Description and bit meanings |
| --- | --- | ---: | --- | --- | --- |
| `data0` | `0x0000_0004` | 32 bits | R/W | `0x0000_0000` | `[31:0]` holds the input or result of an abstract register access. |
| `dmcontrol` | `0x0000_0010` | 32 bits | R/W | `0x0000_0000` | `[31] haltreq` requests halt, `[30] resumereq` requests resume, `[29] hartreset` requests hart reset, `[28] ackhavereset` acknowledges reset, `[3:2]` sets or clears halt on reset, `[1] ndmreset` requests system reset, and `[0] dmactive` controls debug module activation. |
| `dmstatus` | `0x0000_0011` | 32 bits | R | `0x000C_0C32` | `[19:18]` reports reset history, `[17:16]` resume acknowledgement, `[15:14]` nonexistent harts, `[13:12]` unavailable harts, `[11:10]` running harts, and `[9:8]` halted harts. The upper bit in each pair applies to all selected harts and the lower bit to any. `[7] authenticated`, `[6] authbusy`, `[5] hasresethaltreq`, `[4] confstrptrvalid`, and `[3:0] version` report debug module status and capabilities. |
| `abstractcs` | `0x0000_0016` | 32 bits | R | `0x0000_000C` | `[28:24] progbufsize` reports the advertised program buffer size, `[12] busy` indicates an active command, `[10:8] cmderr` reports the command error, and `[3:0] datacount` reports the number of data registers. |
| `command` | `0x0000_0017` | 32 bits | R/W in supplied RTL | `0x0000_0000` | A write issues an abstract command. For Access Register, `[31:24] cmdtype` is `0`, `[22:20] aarsize` is `2` for 32-bit access, `[19] aarpostincrement` enables register-number increment, `[17] transfer` enables transfer, `[16] write` selects direction, and `[15:0] regno` selects the register. T03 leaves `[18] postexec` clear. |
| `sbcs` | `0x0000_0038` | 32 bits | R/W, mixed fields | `0x2004_0407` | `[31:29] sbversion` reports the System Bus Access version, `[22] sbbusyerror` flags an access while busy, and `[21] sbbusy` indicates an active transfer. `[20] sbreadonaddr`, `[19:17] sbaccess`, `[16] sbautoincrement`, and `[15] sbreadondata` control transfers. `[14:12] sberror` reports transfer errors, `[11:5] sbasize` reports address width, and `[4:0]` advertises supported transfer widths. Writing `1` to `[22]` or `0b111` to `[14:12]` clears the corresponding error. |
| `sbaddress0` | `0x0000_0039` | 32 bits | R/W | `0x0000_0000` | `[31:0]` holds the system bus byte address. A write starts a bus read when `sbreadonaddr` is set. |
| `sbdata0` | `0x0000_003C` | 32 bits | R/W | `0x0000_0000` | `[31:0]` holds the bus data. A write starts a bus write. A read returns the buffered word and starts another bus read when `sbreadondata` is set. |

The debugger sends each address directly in the 7-bit DMI address field. Leading zeros are for display. The separate SoC allocation for `shakti003_debug` is `0x0000_0010`–`0x0000_001F`, with no PLIC IRQ assigned.

Access and reset values reflect the supplied SHAKTI RTL. Live `dmstatus` fields may change after reset is released. For abstract-command error recovery, the host writes `0x0000_0000` to `dmcontrol` to reset the debug module, then `0x0000_0001` to reactivate it. Before issuing another command, the host checks that `abstractcs.busy` and `abstractcs.cmderr` are both zero.

## FPGA setup

The T03 wiring assignment identifies board pin 19 as the SWIO connection. Pin 15 (`PD1`) is the internal designation in the address map. The [wiring guide](wiring.md) describes the Pico debug host, waveform capture with a USB logic analyzer, and the separate UART console.

## Verification criteria

| Verification stage | Acceptance criteria |
| --- | --- |
| PHY simulation | Requests and responses complete a round trip at the configured bit rate |
| Core debug simulation | Halt, resume, and register reads return the expected results |
| FPGA demonstration | The host halts and resumes the hart, reads and writes memory, and loads and runs a program |
| Connection reliability | 100 connection cycles complete without failure |

Each simulation test has a `make sim` target and a final `PASS` or `FAIL` result. A failed test produces a nonzero exit status. Hardware verification evidence includes the FPGA build reports and the results for the documented setup.

## Repository layout

| Path | Contents |
| --- | --- |
| `verilog/rtl/debug/` | Portable Verilog-2005 RTL |
| `verilog/dv/debug_<test>/` | Simulation testbenches, C tests where applicable, and Makefiles |
| `verilog/includes/includes.rtl.debug` | RTL source list with one path per line |
| `fpga/debug/` | FPGA integration files and build reports |
| `fw/debug/` | Debug host and demonstration software |
| `docs/debug/` | Architecture, protocol, wiring, interfaces|
