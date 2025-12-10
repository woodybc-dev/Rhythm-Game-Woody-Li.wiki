vga_frame_driver is the module that connects your VGA timing system to your game’s drawing logic. It works together with vga_driver and adds a framebuffer so your game can draw pixels smoothly without flicker.

1. Uses vga_driver to Get Pixel Coordinates & Sync Signals
It instantiates vga_driver to get 
* xPixel, yPixel → current pixel position
* active_pixels → whether the pixel is visible
* frame_done → one pulse per frame
* VGA_R/G/B, sync signals, blanking signals

This gives the module a timing map of exactly when each pixel is being drawn on screen.

2. Stores the Screen in a 160×120 Framebuffer (Virtual Resolution)

The game draws into a virtual screen. 160 × 120 memory pixels, each memory pixel becomes a 4×4 block on VGA. This reduces memory from 640×480 to only 19,200 pixels, making rendering easier. The framebuffer stores 24-bit RGB color for each virtual pixel.

3. Uses Double Buffering to Prevent Flicker

Two memory buffers exist, buffer 0 and buffer 1. Each frame, one buffer is displayed on the screen, the other buffer is written by your game logic, then they swap on the next frame. This avoids tearing or flickering because VGA always reads from a fully completed frame.

4. Accepts Pixel Writes From the Game Logic

Your rhythm game writes to the framebuffer using address, data, and write-enable. Whenever the_vga_draw_frame_write_a_pixel = 1, the module stores that pixel into the draw buffer. This is how modules like rhythm_drawer draw lanes, notes, overlays, text, etc.

5. Reads the Correct Pixel to Output to VGA

As VGA scans each pixel (xPixel, yPixel), the module computes xPixel / 4, yPixel / 4 to find the matching virtual pixel in the framebuffer and sends its RGB value to, VGA_R, VGA_G, VGA_B. So the monitor shows exactly what is stored in the framebuffer.