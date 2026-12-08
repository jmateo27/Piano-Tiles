# Hardware-Accelerated Piano Tiles

A take on the Piano Tiles rhythm game built on a **ZedBoard (Xilinx Zynq-7000)**, where the tiles are generated in hardware from the frequency content of the song being played. ENSC 452 (Advanced Digital System Design) final project at SFU, Jan to Apr 2024. Two-person team.

**Demo and reports:** [project page](https://jmateo27.github.io/#projects) · [my individual report](individualFinalReport_Justin-Mateo_group21.pdf)

## How it works

```
 ARM core 0 (C)                 Programmable logic (VHDL + Xilinx IP)
 ──────────────                 ───────────────────────────────────────────────
 song samples ──► AXI DMA ──AXI-Stream──► FFT (2048-pt) ──AXI-Stream──► Tile generator ──► IRQ
                  (simple mode)                                         (peak bin + magnitude)
 tile array  ◄────────────────── interrupt handler ◄───────────────────────────────┘
 ARM core 1 (C): VGA rendering, menus, score, audio playback
```

1. Core 0 scales the audio to 16-bit real samples and streams them through the **AXI DMA** (simple transfer mode) into a **2048-point FFT** IP.
2. My custom **tile generator IP** speaks AXI-Stream on both sides (`tvalid`/`tready` handshake), computes the magnitude of the first 1024 bins, tracks the peak bin, and raises a **done interrupt** with the result.
3. The interrupt handler appends a tile, thresholding against a running average so only strong notes become tiles.
4. Core 1 draws falling tiles over VGA, plays the song through the audio codec, and scores button presses (hardware debouncer IP that outputs a debounced interrupt).

## My part

- Tile generator IP (VHDL, AXI-Stream), FFT and AXI DMA configuration, and the `pianotiles_io` AXI-Lite register block
- Vivado block design and hardware integration: HP ports for DMA and VGA, per-domain processor resets, clock wizard, IRQ mapping for custom interrupts
- Interrupt handling (buttons, DMA, tile generator) and dual-core software integration in Vitis
- Number sprites for scores, with a Python script that generates the sprite header
- Unit testing the tile generator in ModelSim before integration

## Repo layout

| Path | What's there |
| --- | --- |
| `piano_tiles/Hardware/piano_tiles/` | Vivado 2020.2 project and exported `.xsa` |
| `piano_tiles/Hardware/ip_repo/` | Custom IP: tile generator, debouncer, piano tiles I/O, VGA controller |
| `piano_tiles/Software/piano_tiles/` | Core 0 application (DMA, FFT, tiles, menus, interrupts) |
| `piano_tiles/Software/piano_tiles_core1/` | Core 1 application |

## Tools

Vivado 2020.2 · Vitis 2020.2 · ModelSim · VHDL · C
