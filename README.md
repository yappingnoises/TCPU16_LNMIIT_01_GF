# Tiny General-Purpose Tapeout Targetting Open Silicon 
![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

TIny General-Purpose Tapeout Targetting Open Silicon or TGTTOS is a small, single-cycle 16-bit accumulator CPU designed for a 1x1 Tiny Tapeout tile using the GF180MCU PDK. It has an 8-bit instruction
format, an 8-word program memory, and a serial program-loading interface.

The CPU implements `LOAD`, `ADD`, `SUB`, `SHL`, `XOR`, `JMP`, `JZ`, and
`HALT`. Its 16-bit accumulator is read one byte at a time through the output
pins. See the [Tiny Tapeout project datasheet](docs/info.md) for the full
architecture, instruction set, pin mapping, and programming example.

## Project status

The project is comepleted from the Author's end. RTL design was done using verilog, and the verification was done using cocotb, as recommended by the tiny-tapeout flow. A total of 44 testcases were created and tested across the RTL and Gate-level simulations. 44/44 of them pass without any errors.

For the Backend, the CPU runs at 25 MHz clock frequency. Any higher, you start to get setup violations across the slower corners. STA passes with minor Max Cap violation warnings.
## Run RTL tests

Install Icarus Verilog and the Python packages in
[`test/requirements.txt`](test/requirements.txt), then run:

```sh
cd test
make -B
```

For local GF180 gate-level simulation, first follow the
[Tiny Tapeout local hardening guide](https://www.tinytapeout.com/guides/local-hardening/)
and install the PDK. Then run from `test/`:

```sh
make -B GATES=yes
```

The gate-level flow uses `~/ttsetup/pdk` by default. Override it with
`PDK_ROOT=/path/to/pdk`, if needed. 

## Repository map

- [`src/`](src/) — CPU RTL and Tiny Tapeout wrapper.
- [`test/`](test/) — Cocotb testbenches and simulation setup.
- [`docs/info.md`](docs/info.md) — datasheet content consumed by Tiny Tapeout.
- [`docs/design.md`](docs/design.md) — architecture, implementation decisions,
  and spaces for generated schematics.
- [`docs/verification.md`](docs/verification.md) — how to run tests, what they
  currently check, CI workflows, and hardening evidence.
- `runs/wokwi/` — local hardening logs and generated artifacts when a flow has
  been run; these outputs are not tracked in the repository.

## Tiny Tapeout resources

- [Tiny Tapeout](https://tinytapeout.com/)
- [Local hardening guide](https://www.tinytapeout.com/guides/local-hardening/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
