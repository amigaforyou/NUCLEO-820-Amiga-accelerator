# Nucleo-820 — 68EC020 accelerator for the Amiga 500

Nucleo-820 is an accelerator for the Amiga 500 that plugs into the side
expansion port. It runs a Motorola 68EC020 at 28.375 MHz with up to 11 MB of
32-bit memory, Kickstart in on-board flash, MapROM, a fast IDE interface and a
battery-backed real-time clock. All glue logic is in one Xilinx XC95288XL CPLD;
the firmware is written in Verilog and comes with a simulation test suite.

The original 68000 can stay in its socket: the board detects it after reset
and takes the bus over. No soldering inside the Amiga is needed.

## Features

- **68EC020 at 28.375 MHz** — four times the Amiga 7 MHz clock, from a
  zero-delay PLL, so the board stays in phase with the motherboard. The
  instruction cache is enabled.
- **8 MB Fast RAM** — 32-bit EDO DRAM, AUTOCONFIG (Zorro II) at `$200000`,
  4 clocks (141 ns) per read or write.
- **1.5 MB at `$C00000`** — the "slow RAM" / Ranger / trapdoor area, served
  by the board's own DRAM at Fast RAM speed. Kickstart finds it by itself.
- **1.5 MB bonus RAM at `$A00000`** — like the "Bonus" RAM of the RIDE
  board; added to the system by the `NucMem` tool.
- **Kickstart in flash** — 1 MB 29F800 with two Kickstart images, selected by
  a DIP switch, plus an emergency boot from the motherboard ROM.
- **Flash programming from the Amiga** with the `NucFlash` tool; one DIP
  switch is a hardware write protect.
- **MapROM** — Kickstart is copied to 32-bit RAM at `$F80000` and
  write-protected. It survives Ctrl-Amiga-Amiga, and a Kickstart file can be
  tried without flashing.
- **IDE, two modes (DIP switch)**:
  - **RIDE mode** — AUTOCONFIG boot ROM with `lide.device` from the flash,
    autoboot from Kickstart 1.3 up, about 5.6 MB/s;
  - **Gayle mode** — A600-compatible registers at `$DA0000`, works with the
    Kickstart `scsi.device`.
- **Real-time clock** — Epson RTC-62421 at `$DC0000` with a battery, seen by
  the system like the clock of an A500 trapdoor expansion.
- **Works with or without the 68000** in its socket.

## Memory map

Addresses the board answers itself. Everything else goes to the Amiga bus as
68000 cycles (chip RAM, custom chips, CIAs, the motherboard ROM).

| Address | Size | What | Port |
|---|---|---|---|
| `$200000–$9FFFFF` | 8 MB | Fast RAM (AUTOCONFIG Zorro II) | 32-bit |
| `$A00000–$B7FFFF` | 1.5 MB | Bonus RAM (`BONUSRAM = 1`), added by `NucMem` | 32-bit |
| `$C00000–$D7FFFF` | 1.5 MB | Slow RAM window (`SLOWRAM = 3`), found by Kickstart | 32-bit |
| `$DA0000–$DAFFFF`, `$DE0000–$DE7FFF` | — | IDE in Gayle mode | 16-bit |
| `$DC0000–$DCFFFF` | — | RTC-62421 clock on the board | 16-bit, 7 MHz cycle |
| `$E00000–$E7FFFF` | 512 KB | Flash write window (only while `NucFlash` enables it) | 16-bit |
| `$E80000–$E8FFFF` | — | AUTOCONFIG, until the boards are configured | 16-bit |
| `$E90000–$EFFFFF` | 128 KB | IDE board in RIDE mode (base given by the system, usually `$EA0000`) | 16-bit |
| `$F70000–$F7FFFF` | — | Board registers (`$F7FF00` MapROM, `$F7FF02` flash) | 16-bit |
| `$F80000–$FFFFFF` | 512 KB | Kickstart: flash, MapROM copy in DRAM, or motherboard ROM | 16 / 32-bit |

After a reset the Kickstart is also visible at `$000000–$07FFFF` until the
first read from `$F8xxxx`, as on a stock A500.

The two DRAM chips hold 16 MB, and every bus address maps to the same DRAM
address: Fast RAM, the slow RAM window, the bonus RAM and MapROM sit in
different parts of the chips and never overlap. The DRAM is refreshed every
14.1 µs, also while the Amiga is held in reset, so MapROM and the slow RAM keep
their contents across Ctrl-Amiga-Amiga.

The CIA addresses (`$BFD000`, `$BFE001`) and the rest of `$B80000–$BFFFFF`
always stay on the Amiga bus.

## Hardware

| Part | Function |
|---|---|
| Motorola 68EC020 | CPU, 24-bit address bus, 256-byte instruction cache |
| Xilinx XC95288XL-10 TQ144 | All logic: DRAM controller, Amiga bus, IDE, AUTOCONFIG, flash, bus arbitration |
| 2 × Samsung K4E641612E | 16 MB EDO DRAM (8 MB Fast RAM + windows + MapROM) |
| 29F800 (top or bottom boot) | 1 MB flash, 16-bit: Kickstart images and the IDE boot ROM |
| ICS570B | Zero-delay PLL: Amiga 7 MHz × 4 = 28.375 MHz CPU clock |
| 74LVC245 | DRAM and Amiga data bus buffers |
| 74HCT245 | IDE data buffers |
| Epson RTC-62421 + battery | Real-time clock |
| 44-pin 2.0 mm header | IDE (2.5" drives, CF and SD adapters) |
| 6-way DIP switch SW1 | Kickstart source and image, IDE mode, flash write enable |
| JTAG header | CPLD programming |

The board plugs into the 86-pin side expansion port of the A500. The CPU
clock is derived from the motherboard clocks, so a PAL machine gives
28.375 MHz.

There is no FPU: coprocessor cycles end with a bus error, so FPU
instructions trap to the F-line handler as on a stock 68EC020 system.

### Using the board with the 68000 in its socket

After power-on the board requests the bus (`/BR`) and holds it with `/BGACK`
for as long as the power is on. It then looks for the E clock on the
expansion port:

- **68000 present** — E comes from the 68000, the board uses it for CIA cycles;
- **68000 removed** — the board generates E and VMA itself.

Without a 68000 the `/BG` line must not float: it needs a pull-up (R17 in the
current schematic). Without the pull-up the Amiga may not start.

## DIP switch SW1

ON closes the line to ground. Switches 1–3 are read at reset (power-on or
Ctrl-Amiga-Amiga), so they can be changed while the machine runs and take
effect after the next reset. Switch 6 acts at once.

| SW1 | Name | OFF | ON |
|---|---|---|---|
| 1 | `ROM_SEL` | Kickstart from flash | Kickstart from the motherboard ROM (emergency boot) |
| 2 | `IMG_SEL` | Image 0 (flash `$00000`) | Image 1 (flash `$C0000`) |
| 3 | `IDE_SEL` | IDE in RIDE mode (`lide.device` from flash) | IDE in Gayle mode (`scsi.device` from Kickstart) |
| 4 | — | reserved | — |
| 5 | — | reserved | — |
| 6 | `FL_WR_E1` | Flash write disabled in hardware | Flash write enabled (needed by `NucFlash`) |

Turn SW1-6 off after flashing, so no program can damage the flash by accident.

## Kickstart and flash

### Flash layout

Addresses are byte offsets in the chip, in Amiga byte order (as in `.rom`
files). The layout is the same in RIDE and Gayle mode.

| Flash offset | Size | Contents | Used when |
|---|---|---|---|
| `$00000–$7FFFF` | 512 KB | Image 0: Kickstart 512 KB (a 256 KB file is written twice) | SW1-2 off |
| `$80000–$9FFFF` | 128 KB | IDE boot ROM: `lide-word.rom` (32 KB) four times | RIDE mode |
| `$A0000–$BFFFF` | 128 KB | free | — |
| `$C0000–$FFFFF` | 256 KB | Image 1: Kickstart 256 KB only (1.x, DiagROM) | SW1-2 on |

The selected image appears at the usual Kickstart address `$F80000`.

### Flashing from the Amiga

A running Kickstart cannot be rewritten in place (the chip returns no data
while it erases), so it is moved to RAM first:

```
NUCFLASH INFO                      ; chip ID, CPLD firmware, what is in the images
NUCFLASH READ DH0:flash_old.bin    ; full 1 MB backup
MAPROM                             ; only if you overwrite the running image
NUCFLASH KICK0 kick.rom            ; or KICK1 / LIDE
MAPROM OFF                         ; reboot into the new flash contents
```

If the flash is empty or broken, set SW1-1 (motherboard ROM) and SW1-6, boot
from a floppy and flash the image the same way.

### Board registers

The registers are bytes on D31–D24 and repeat in the whole `$F70000–$F7FFFF`
range. A write only takes effect with the key `%100101` (`$25`) in bits 5–0.

| Address | Register | Bits |
|---|---|---|
| `$F7FF00` | MapROM | 7 `MAP` = Kickstart from DRAM; 6 `WEN` = writes to `$F80000–$FFFFFF` go to DRAM. `$25` off, `$65` load, `$E5` MapROM writable, `$A5` MapROM protected |
| `$F7FF02` (write) | Flash | 7 `FEN` = flash window on; 6 `BANK` = half of the flash in the window (0 = `$00000–$7FFFF`, 1 = `$80000–$FFFFF`) |
| `$F7FF02` (read) | Flash / status | 7 `FEN`, 6 `BANK`, 5 `IMG` (image 1 running), 4 `ROMEN` (Kickstart from flash), 3 `RIDE` (RIDE mode), 2–0 layout signature `%011` |
| `$E00000–$E7FFFF` | Flash window | 256K words of the selected half: word n at `$E00000 + 2n`, read and write (when `FEN = 1`) |

The MapROM register is not cleared by a reset: a MapROM copy lives until the
power is switched off.

## IDE

| | RIDE mode (SW1-3 off) | Gayle mode (SW1-3 on) |
|---|---|---|
| Driver | `lide.device` 40.12 from the flash, autoboot | `scsi.device` from Kickstart (A600/A1200 type) |
| Seen by the system as | AUTOCONFIG Zorro II I/O board, manufacturer 5194, product 9, 128 KB | Gayle registers at `$DA0000` |
| Kickstart | 1.3 and up | 3.x with the Gayle `scsi.device` |
| Measured speed | about 5.6 MB/s | lower than RIDE |

The IDE timings are ATA PIO4 (fits CF and SD adapters): one data word takes
6 clocks to read and 7 to write. In RIDE mode the drive registers are at
offset `$1000` (CS0) and `$2000` (CS1) of the board, register number in
A11–A9, as on the RIDE board, so the unmodified `lide.device` works.

`lide.device` must be the 16-bit build `lide-word.rom` (the same WORDWIDE
build as for the N2630). The byte-wide `lide.rom` of the RIDE project does not
fit this board, and `NucFlash` refuses to write it.

## Memory beyond the 8 MB

| Window | Size | How it gets into the system |
|---|---|---|
| `$C00000–$D7FFFF` | 1.5 MB (`SLOWRAM` 0 / 512 KB / 1 MB / 1.5 MB) | Kickstart finds it at boot, like trapdoor RAM |
| `$A00000–$B7FFFF` | 1.5 MB (`BONUSRAM` 0 / 1.5 MB / 1.875 MB) | `NucMem` in `S:Startup-Sequence` |

Both windows are 32-bit and as fast as the Fast RAM. With the slow RAM window
on, a memory board in the A500 trapdoor is hidden; remove it or switch it
off. Programs that boot from a floppy see the `$C00000` memory but not the
bonus RAM, because `NucMem` has not run yet.

On the A500 the whole `$A00000–$BFFFFF` range belongs to the CIAs (most of it
as mirrors). Software that accesses a CIA through a mirror inside
`$A00000–$B7FFFF` would hit the bonus RAM instead; build with `BONUSRAM = 0`
if such a program shows up.

## Software

| Tool | Version | Folder | What it does |
|---|---|---|---|
| `NucFlash` | 1.2 | `nucflash/` | Writes Kickstart images, the IDE ROM or a full flash image from the Amiga; backs up the flash |
| `MapROM` | 1.0 | `maprom/` | Kickstart in RAM: copy the running one, load a file, switch off |
| `NucMem` | 1.0 | `nucmem/` | Adds the bonus RAM at `$A00000` to the system |
| `mkflash.py` | — | `V2_2026/` | Builds a 1 MB flash image for an external programmer |

All Amiga tools are small position-independent 68020 programs assembled with
GNU `as`; each folder has the source, the binary and a `build.txt`. `NucFlash`
and `NucMem` also come with a `vamos` test that runs the real binary against an
emulated board.

### NucFlash

| Command | Action |
|---|---|
| `NUCFLASH INFO` | CPLD firmware, IDE mode, Kickstart source, flash chip ID, contents of the images and the IDE ROM, raw register values |
| `NUCFLASH READ <file>` | Saves the whole flash (1 MB) to a file |
| `NUCFLASH WRITE <file> [offset]` | Writes a file as is, from a byte offset (default 0) |
| `NUCFLASH KICK0 <file>` | Kickstart 256 or 512 KB into image 0 |
| `NUCFLASH KICK1 <file>` | Kickstart 256 KB into image 1 |
| `NUCFLASH LIDE <file>` | `lide-word.rom` into the IDE ROM area |

`NucFlash` erases and writes only the sectors that change and verifies each
one, turns byte-swapped Kickstart files around by itself, and refuses to write
over the Kickstart that is running. It needs about 1.1 MB of free memory.
Version 1.1 or newer is needed for CPLD firmware step 18 and later.

### MapROM

| Command | Action |
|---|---|
| `MAPROM` | Copies the running Kickstart to RAM and switches to it without a reboot |
| `MAPROM <file>` | Loads a 256 or 512 KB Kickstart from a file and reboots into it |
| `MAPROM OFF` | Back to Kickstart from flash or ROM, with a reboot |
| `MAPROM STATUS` | Where Kickstart runs from and whether the copy is write-protected |

### NucMem

Put `NucMem` into `C:` and call it near the start of `S:Startup-Sequence`,
after `SetPatch`. It checks that the bonus RAM window exists and how big it is
(the test never touches a CIA register), puts a memory header at `$A00000` and
links it into the exec memory list (`MEMF_FAST | MEMF_PUBLIC`, priority −5).
It works from Kickstart 1.2 up and does nothing if the memory is already in
the list. Return codes: 0 added or already there, 5 no bonus RAM window
(older firmware or `BONUSRAM = 0`), 20 no Nucleo board found.

### mkflash.py

```
python mkflash.py --img0 kick314.rom --lide lide-word.rom --img1 diag256.rom -o flash.bin
```

| Option | Action |
|---|---|
| `--img0 <file>` | Kickstart 256 or 512 KB into image 0 |
| `--img1 <file>` | Kickstart 256 KB into image 1 |
| `--lide <file>` | `lide-word.rom` at `$80000`, four times (checks that it is the 16-bit build) |
| `--base <file>` | Start from an existing 1 MB image (e.g. a `NUCFLASH READ` backup) and replace only what is given |
| `--swap` | Swap the bytes of every word, for programmers that expect the low byte first |
| `-o <file>` | Output image (required) |

Unused areas are filled with `$FF`.

## CPLD firmware

### Modules

| File | Module | Function |
|---|---|---|
| `nucleo820_xc95288xl.v` | `nucleo820_144` | Top level: address decoding, data bus, registers, bus arbitration |
| `fast.v` | `fastmem` | DRAM controller: Fast RAM, slow RAM and bonus windows, MapROM, CBR refresh |
| `kickrom.v` | `kickrom` | Kickstart from flash, IDE boot ROM, flash write window |
| `IDE.v` | `gayle` | IDE in Gayle or RIDE mode |
| `autoconfig.v` | `autoconfig` | AUTOCONFIG for the Fast RAM board and the RIDE IDE board |
| `m6800.v` | `amiga_bus` | 68000-style cycles on the Amiga bus, 6800 cycles (E/VMA) for the CIAs, 68000 detection |
| `nucleo820_144.ucf` | — | Pin assignment for the current PCB |

Signal names are explained in `NAMING.txt`; each source file starts with a
history of the changes, step by step.

### Build options

Parameters at the top of `nucleo820_xc95288xl.v` (and `fast.v`):

| Parameter | Default | Values |
|---|---|---|
| `IDE_MODE` | 2 | 0 = Gayle, 1 = RIDE, 2 = selected by SW1-3 |
| `SLOWRAM` | 3 | `$C00000` window: 0 off, 1 = 512 KB, 2 = 1 MB, 3 = 1.5 MB |
| `BONUSRAM` | 1 | `$A00000` window: 0 off, 1 = 1.5 MB, 2 = 1.875 MB (`$A00000–$BDFFFF`) |
| `SLOW_EARLY`, `BONUS_EARLY` (`fast.v`) | 1 | 1 = reads from the window in 4 clocks, 0 = 5 clocks (shorter logic if timing gets tight) |
| `CACHE_EN` | 1 | 0 disables the 68EC020 instruction cache in hardware (for tests) |

### Building

1. Open `Nucleo820_xc95288xl.xise` in Xilinx ISE 14.7 (device
   XC95288XL-10-TQ144) and run *Implement Design*.
2. Run `run_all.bat`: seven ISim test benches (Fast RAM, Gayle IDE, Amiga
   bus, AUTOCONFIG, Kickstart ROM, bus arbitration, RIDE / whole CPLD); the
   results are summarised in `tests_summary.txt`.
3. Run `timing.bat` for the static timing report
   (`nucleo820_144_html/tim/timing_report.htm`).
4. Program `nucleo820_144.jed` through the JTAG header (for example with
   iMPACT).

Current firmware (step 22): 221 of 288 macrocells and 786 of 1440 product
terms used; the shortest clock period is 29.2 ns against 35.2 ns at
28.375 MHz, with no failing paths.

## Status and known limits

- Firmware step 22. Fast RAM, the 1.5 MB slow RAM window (games and demos),
  Kickstart from flash, MapROM, RIDE-mode IDE and flashing with `NucFlash` work
  on hardware. The bonus RAM window is new and has so far been checked in
  simulation only.
- Tested with Kickstart 3.1.4 (46.143) from flash.
- The 68EC020 has a 24-bit address bus: 16 MB address space, no Zorro III.
- IDE `IORDY` is only used by a Gayle-only build (`IDE_MODE = 0`); with the
  default switch-selected mode the PIO4 timings are fixed.
- Kickstart ROM images are not included; use your own legally obtained ROMs.

## Repository layout

| Path | Contents |
|---|---|
| `V2_2026/*.v`, `nucleo820_144.ucf`, `Nucleo820_xc95288xl.xise` | CPLD firmware and ISE project |
| `V2_2026/test_*.v`, `run_*.bat`, `run_all.bat`, `timing.bat` | Test benches and scripts |
| `V2_2026/mkflash.py` | Flash image builder |
| `V2_2026/nucflash/`, `maprom/`, `nucmem/` | Amiga tools: source, binary, build notes |
| `V2_2026/NAMING.txt` | Signal names |
| `kicad_nucleo/A500_NUCLEO/` | Schematic and PCB (KiCad) |
| `kicad_nucleo/*.kicad_sym`, `MC68EC020.pretty/` | Symbol and footprint libraries (68EC020, ICS570B, RTC-62421) |

## Credits

- [`lide.device`](https://github.com/LIV2/lide.device) by Matt Harlum (LIV2),
  GPL-2.0-only. The RIDE mode of this board follows the register layout of his
  [RIDE](https://github.com/LIV2/RIDE) board, so the driver works unchanged;
  the bonus RAM idea also comes from RIDE.

## License

Not chosen yet.
