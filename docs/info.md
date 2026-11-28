<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is the unmodified starter design from the Tiny Tapeout Verilog template, renamed `tt_um_bhoot1234567890_adder` because the portal requires a unique top-module name: it drives `uo_out` with the sum of `ui_in` and `uio_in` and ties `uio_out` and `uio_oe` to zero. It exists to time how long an unaffiliated individual needs to get from an empty template to a hardened, verified GDSII layout using only a browser.

## How to test

After fabrication, set the eight `ui_in` switches and the eight `uio_in` pins to two numbers; the eight `uo_out` LEDs show their 8-bit sum. The cocotb testbench in `test/` exercises the design in RTL simulation, and the `gds` workflow repeats it on the gate-level netlist.

## External hardware

None beyond the Tiny Tapeout demo board.
