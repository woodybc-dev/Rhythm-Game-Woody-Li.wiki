vga_frame.v


This file uses a RAM that stores data for a VGA framebuffer. It uses a 15-bit input where words represent RGB color values. On each rising edge of the clock data is written and stored into the memory at the given address. The output 'q' represents the stored data. This system can read from any pixel location and writing only can occur when 'wren' is enabled. This module allows an FPGA to store, retrieve, and update image information for a video output. 
