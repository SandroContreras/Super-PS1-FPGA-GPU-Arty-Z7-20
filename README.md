# Super PS1 FPGA GPU (Arty Z7-20)

A custom Verilog 3D GPU and Linux-based PlayStation 1 emulation system built on the Digilent Arty Z7-20 FPGA, designed to exceed original PS1 hardware specs with 720p HDMI output, hardware Z-buffering, and perspective-correct texture mapping.

## Project Milestones

- [ ] **Milestone 1: HDMI Color Bars (`hdmi_test.v`)**
  - **Goal:** Output a 720p (1280×720) color-bar test pattern from pure Verilog over HDMI.
  - **Focus:** Vivado workflow, HDMI timing signals (HSync, VSync, pixel clock), and Arty Z7-20 pin constraints (`.xdc`).
  - **Win:** Colored stripes displayed on a monitor directly from FPGA fabric.

- [ ] **Milestone 2: Hardware Triangle on Screen (`triangle_demo.v`)**
  - **Goal:** Render a solid-colored triangle using hardcoded `(X, Y)` coordinates in Verilog.
  - **Focus:** Edge-function rasterization math using Zynq-7020 DSP48 slices.
  - **Win:** First hardware-rendered polygon displayed live over HDMI.

- [ ] **Milestone 3: Smooth Color Gradient (`gouraud_shader.v`)**
  - **Goal:** Assign RGB colors to each triangle vertex and interpolate smoothly across pixels.
  - **Focus:** Fixed-point color interpolation (Gouraud shading).
  - **Win:** Smoothly shaded RGB triangle rendered in hardware.

- [ ] **Milestone 4: ARM CPU Control (`axi_gpu_reg.v`)**
  - **Goal:** Enable the Zynq ARM Cortex-A9 processor and send live `(X, Y)` coordinates from C code to animate the triangle at 60 FPS.
  - **Focus:** AXI4-Lite memory-mapped registers bridging software and custom Verilog logic.
  - **Win:** Real-time triangle animation controlled by C software.

- [ ] **Milestone 5: DDR3 Framebuffer & Depth Sorting (`fb_zbuffer.v`)**
  - **Goal:** Render multiple overlapping 3D triangles per frame into DDR3 RAM with a hardware Z-buffer.
  - **Focus:** AXI4-Full memory bursts and 16-bit hardware depth testing.
  - **Win:** Rotating 3D mesh rendered cleanly without polygon flickering.

- [ ] **Milestone 6: Textured Polygons & HD Toggle (`texture_unit.v`)**
  - **Goal:** Store paletted textures in on-chip Block RAM and map them onto 3D triangles, with a physical board switch to toggle classic PS1 affine mode vs. HD perspective-correct mode.
  - **Focus:** UV interpolation, perspective division, and Block RAM texture caching.
  - **Win:** Textured 3D models running on custom silicon logic.

- [ ] **Milestone 7: Linux & PS1 Emulator Integration (`gpu_fpga.c`)**
  - **Goal:** Boot Linux on the ARM cores, compile `PCSX-ReARMed`, and forward PS1 `GP0` draw commands directly to the custom Verilog GPU.
  - **Focus:** Linux Userspace I/O (`/dev/uio0`) and custom emulator GPU plugin integration.
  - **Win:** Booting and playing PS1 games (e.g., *Persona 2*, *Final Fantasy VII*) accelerated by the custom FPGA GPU.
