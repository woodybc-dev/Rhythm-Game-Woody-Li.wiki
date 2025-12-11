vga_end_screen_overlay is the module that draws your result screen after the chart ends.

This module only draws when end_mode = 1. Otherwise, it stays off and lets the normal game graphics show. It works in virtual coordinates (vx, vy) over a 160×120 grid and uses a tiny 3×5 pixel font to write text.

It shows 6 text lines, starting at FIRST_LINE_Y:
* Line 0 – Shows either
* "FAILED" in red if score_value < 700000, or
* "CLEARED" in green otherwise.
* Line 1 – SCORE: xxxxxxx using score_d6..score_d0.
* Line 2 – RATING: XX using the same logic as your rating system (F, C, b, A, S, SS).
* Line 3 – CHART SELECTION: X (1 or 2 from chart_select).
* Line 4 – HIT AMOUNT: XX derived from hit_count.
* Line 5 – SPEED: x.x (like 1.0, 2.0, 3.0) based on note_speed.

Inside, it figures out which line and which character cell the current pixel belongs to, chooses the correct ASCII character for that position (e.g., "S", "C", digits, etc.), uses glyph_pixel to decide if that pixel should be on for that character, and sets overlay_on and outputs the text color (green or red for the first line, white for all other lines).