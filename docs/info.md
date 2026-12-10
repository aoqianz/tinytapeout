## How it works

A 128 by 128 pixel bitmap stores the outline of a character. The circuit reads one bit per pixel as it scans a 640 by 480 VGA frame. At a 25.175 MHz pixel clock, the monitor refreshes at approximately 60 Hz. The sprite moves one pixel along each axis per frame and reverses direction at the display edges.

Input 0 selects the display mode. With the input low, a single character moves over a black background. With it high, the bitmap repeats every 128 pixels across the screen. Input 1 enables a palette that advances when the sprite reaches an edge. With input 1 low, the outline is white.

## How to test

Connect a Tiny VGA Pmod to the dedicated output header and attach a VGA monitor. Select this design, apply the 25.175 MHz clock, and pulse reset low. Set input 0 high and input 1 low to see the tiled white characters. Set input 0 low to see a single bouncing character. Set input 1 high to enable the changing colors.

## External hardware

Tiny VGA Pmod, VGA cable, and VGA monitor.
