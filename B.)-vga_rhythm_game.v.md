This top module code This module combines controls, graphics, scoring, and game logic to run a complete 4-lane rhythm game on the DE1-SoC board. The module is the main controller that reads switches and keys, chooses the chart and speed, draws the game screen, tracks hits and score, and displays results at the end.

1. For inputs and controls, KEY[3:0] are the hit buttons for the four lanes; SW[9] enables or disables reset on KEY[0]; SW[2] selects the chart (Chart 1 or Chart 2); SW[1:0] selects note speed (1×, 2×, or 3×).

2. For VGA display, a framebuffer system (vga_frame_driver) draws everything on the screen like lanes, falling notes, hit line, score digits, “CHART 1 / CHART 2” labels, "READY / SET / GO" labels, and end-screen results. The [rhythm_drawer](https://github.com/woodybc-dev/Rhythm-Game-Woody-Li/wiki/D.)-rhythm_drawer.v) module decides what to draw and when.

3. For gameplay logic, the rhythm_drawer module loads the selected chart, moves notes down the screen at the selected speed. Detects hits when the player presses the correct key at the correct time. Sends drawing commands to the framebuffer. Shows the end screen when the chart is finished.

4. For scoring and rating, every successful hit creates a hit_pulse, score_manager adds score up to a maximum of 1,000,000 (full combo), score_to_digits converts score to displayable digits for the VGA, rating_decoder outputs the final rank (F, C, b, A, S, or SS).

5. For seven-segment displays, the HEX displays show: HEX0–HEX1 → total hits; HEX2–HEX3 → note speed; HEX4–HEX5 → final rating.