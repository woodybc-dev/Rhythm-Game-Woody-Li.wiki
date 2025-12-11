vga_score_overlay is module that draws the player's score on the VGA screen using a small 3×5 pixel font. It displays 7 digits "d6 d5 d4 d3 d2 d1 d0" so scores up to 9999999 can be shown.

1. Works in “virtual pixel” space (160×120)

The VGA game uses a downscaled grid (160×120) to make drawing easier. This module receives the current virtual pixel location being drawn. It decides whether this pixel belongs to part of the score.

2. Uses a built-in 3×5 font for digits

Each number (0–9) is stored as a 15-bit bitmap. The function digit_pixel_on returns 1 if that specific dot of that digit should light up.

3. Computes which digit and which column the pixel belongs to 

The score starts at (SCORE_X, SCORE_Y). Each digit is 3 pixels wide, with 1 pixel of spacing. The module determines which digit the pixel is in, which column inside the digit, and which row inside the digit. If the pixel is inside a digit and the font says the dot should be on and draw it.

4. Draws the score in a bright orange color

When the pixel belongs to a digit, it displays a color. Otherwise, the overlay is transparent.