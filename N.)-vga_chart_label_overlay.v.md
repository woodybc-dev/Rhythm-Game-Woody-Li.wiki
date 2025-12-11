vga_chart_label_overlay is a small VGA drawing module that displays the text "CHART 1" or "CHART 2" on the screen, depending on which chart is selected.

1. Uses a Tiny 3×5 Pixel Font

Each character (C, H, A, R, T, and digits 0–9) is stored as a 3×5 bitmap inside the module. The function glyph_pixel determines whether a specific dot of a letter should light up.

2. Computes Whether the Current Pixel Is Part of the Label

The module receives vx, vy → virtual pixel coordinates and chart_digit → 1 or 2. It checks whether this pixel is inside the label's bounding box (based on LABEL_X, LABEL_Y), which character cell (C/H/A/R/T/digit) they are in, which dot inside that character, and which dot is supposed to be ON according to the font bitmap.

3. If the Dot Belongs to the Text → Light It Up
If it is a valid font pixel, overlay_on = 1, and overlay_r,g,b = bright yellow color. Otherwise, overlay_on = 0  (transparent). This allows higher-priority layers (score, start overlay, etc.) to override it when needed.

4. Character Layout
The label has 6 characters: C H A R T [digit]. Each has:
* Width = CHAR_W = 3 pixels
* Height = CHAR_H = 5 pixels
* A gap between characters = CHAR_GAP

The module spaces them correctly so the text is readable.