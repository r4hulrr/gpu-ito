# v1 design

<p align="center">
  <img src="V1.svg" alt="v1 block diagram" width="350">
</p>

*High level idea of V1.*

The purpose of v1 is just to brighten a photo: load each pixel, double it, cap it at 255, store it.

Some terms before going through the design blocks:

A thread is one run of the program, and it handles one pixel. A warp is 4 threads (limited by number of lanes) that run the same instruction at the same time, one on each lane. So warp 0 does pixels 0-3, warp 1 does 4-7, and so on. The core holds 16 warps, so that's up to 64 pixels at once.

Now let's go through the purpose of each block:

## Blocks

### Host via UART
The host sends the program to I-mem, the image to data mem, and the warp count and start to the control regs (needed to tell the core to start operation). When it's done, it reads the new image back. I picked UART since it's simple enough for v1.

On the FPGA side there's a small loader that takes the bytes coming in and writes them to the right place.

### Control regs
Three values the host and the dispatcher use to talk to each other. These aren't the registers the threads use.
- **count**: how many warps the image needs. E.g. 320x240 is 76,800 pixels, so 19,200 warps.
- **start**: host sets this to kick things off.
- **done**: dispatcher sets this when the whole image is finished.

### Dispatcher
Hands out the work. It's basically a counter that goes from 0 up to count.

On start, it fills all 16 slots in the warp table. After that, whenever a slot is empty, it puts the next warp number in it, sets its PC to 0 and marks it ready. Once it has handed out everything and all 16 slots are empty, it sets done.

### Warp table
16 slots, one per warp in the core. Each slot keeps:
- the PC
- the state: empty, ready or waiting
- the warp number, so the threads know which pixels are theirs

When the scheduler picks a warp, its PC moves to the next instruction and it goes to waiting. It changes again when one of these reports back (instructions are explained in isa.md):
- lanes finished an ID, LI, ADD or MIN: ready
- memory unit finished a LOAD or STORE: ready
- decoder saw an EXIT: empty

So a warp only ever has one instruction in the pipeline, which means no forwarding.

### Scheduler
Every cycle, it looks at the warp table, picks one ready warp and sends its PC to I-mem. The slot and warp number go down the pipeline with the instruction. If nothing's ready, it sends nothing that cycle.

### I-mem
Holds the program. There's only one copy, and every warp runs it using its own PC.

### Decoder
Works out what the instruction is, which registers it uses and if there's a constant in it. Then it sends the same thing to all 4 lanes. If it's an EXIT, it tells the warp table.

### Lanes
4 of them, all doing the same instruction on different pixels. Each one has:
- **reg file**: 32 registers for each of the 16 warps, so 512 per lane. The slot number picks which 32 to use. They never get reset, so assume they're garbage until the program writes them.
- **ALU**: does ADD and MIN.

ID gives each thread its own number, which is warp number x 4 + lane. So warp 2 gets 8, 9, 10 and 11.

### Memory unit
Handles LOAD and STORE. It takes 4 addresses, one from each lane, and talks to data mem. For a LOAD it writes the 4 values back to the lanes. When all 4 are done, it tells the warp table that the warp is ready again.

STORE waits until the write has actually happened. That way, if a warp has exited, its pixels are definitely in memory.

### Data mem
Block RAM with the input image and the output image. 1 byte per pixel, grayscale. The host only touches it before start and after done, so it never clashes with the memory unit.

## Example walkthrough

Say warp 2 gets pixels 20, 50, 150 and 255.

1. Dispatcher puts warp 2 in a slot, with its PC at 0.
2. Scheduler picks it. ID gives the threads 8, 9, 10 and 11.
3. LOAD reads pixels 8-11. This takes a while, so warp 2 waits and the scheduler runs other warps. That's the whole point of having 16.
4. Data comes back and warp 2 is ready again. ADD doubles it to 40, 100, 300 and 510.
5. MIN with 255 gives 40, 100, 255 and 255.
6. STORE writes them to the output image.
7. EXIT empties the slot, and the dispatcher puts the next warp in.

This is still high level design and block level implementations will have to still be decided (i.e. which scheduling algorithm to use etc)
