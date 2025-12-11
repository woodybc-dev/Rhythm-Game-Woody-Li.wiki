rhythm_drawer is the heart of the rhythm game. It is responsible for everything the player sees on VGA and everything that happens during gameplay.
This module selects and runs the chart, it loads either module Chart 1 or Chart 2 depending on SW2. rhythm_drawer receives all note positions, active flags, and hit pulses from these chart modules.

1. This module moves notes and detects hits. Every video frame, notes fall down the screen at a speed set by SW1–SW0 (1×, 2×, 3×). If the player presses the correct lane key while the note overlaps the hit line, the chart module sends a hit pulse. rhythm_drawer forwards this hit pulse to the score system.

2. This module also generates all graphics for VGA. For every virtual pixel, it computes the base gameplay screen for lanes, white separators, green judgment line, and notes (orange = single, cyan = double). Then applies overlays in priority order: "READY / SET / GO", numeric score (7 digits), "CHART" label (CHART 1 or CHART 2), and end-screen (Cleared / Failed, Score, Rating, Hit Amount, Speed). Everything is written into the framebuffer.

3. This module controls the start and end of the game as well. Before the chart begins, a 3-phase animation shows: READY → SET → GO. After the chart finishes, end_mode becomes active and a full-screen end page appears showing: "Cleared / Failed", final score, rating, chart number, hit count, and speed. This replaces all gameplay drawing.

4. This module uses frame-based drawing FSM, which is actually a simple state machine: S_IDLE → waits for the next frame; S_DRAW → draws the entire 160×120 virtual frame pixel by pixel. After finishing a frame, it waits for the next frame_done from the VGA driver.