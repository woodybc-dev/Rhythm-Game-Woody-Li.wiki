vga_driver is the module that creates all timing signals needed for a VGA monitor at 640×480 @ 60 Hz. It does not draw graphics—it only tells the monitor where and when pixels should appear. This module produces the pixel clock, screen coordinates, sync pulses, and “active area” signals required for 640×480 VGA output, and sends a frame_done pulse every frame so your game can update once per refresh.

1. Generates the VGA Pixel Clock (25 MHz)

The input system clock is 50 MHz. The module divides it by 2:

vga_clk = ~vga_clk;

This creates a 25 MHz pixel clock, which VGA needs.

2. Counts the Current Pixel Position (xPixel, yPixel)

Every rising edge of vga_clk, the module increments xPixel from 0 → 799. When a line ends, yPixel increments 0 → 524. These include active area + front porch + sync pulse + back porch. This lets the rest of the system know: “Which pixel am I drawing right now?”

3. Generates Horizontal and Vertical Sync Signals

Based on the VGA timing ranges: hsync = low during xPixel 656–751; vsync = low during yPixel 490–491. These pulses tell the monitor when a line ends, when a frame ends. Without these, the screen would not lock to the image.

4. Indicates When Pixels Are Visible

The monitor only displays pixels when xPixel <= 639 and yPixel <= 479. 
* Inside this area → active_pixels = 1
* Outside it → active_pixels = 0 (blanking region)

The drawing modules use this to know: “Should this pixel be drawn or ignored?”

5. Generates frame_done (One Pulse per Frame)

frame_done = 1 when yPixel reaches the last visible row (479). This is extremely useful for advancing game logic once per frame, updating chart notes, triggering READY/SET/GO timing and controlling animations.