seven_segment converts a 4-bit number (0–9) or certain letter codes into the 7-segment display pattern used on the DE1-SoC board. The DE1-SoC uses active-low segments, meaning 0 = segment ON, and 1 = segment OFF. This module outputs the correct 7-bit pattern (abcdefg) to light up the desired character.

1. Inputs and Outputs

Input: i[3:0] → a 4-bit code representing digits 0–9 and letters used in the game (A, b, C, F, blank)

Output: o[6:0] → the 7-segment ON/OFF pattern

2. How it Works

Inside the always block, the module uses a case statement that maps each input number to a 7-segment pattern. It can display digits or rating letters by feeding the module the correct input code.