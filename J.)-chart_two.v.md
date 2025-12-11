This module is the note script for Chart 2. It adds double-hit notes (two lanes at once) on top of the single-note behavior from Chart 1. This module runs a pattern of mixed single and double notes, controls their falling speed, detects single and double hits correctly (double = 2 pulses), handles READY/SET/GO, and will end the game when the entire chart is finished.

1. Start → READY / SET / GO (Just like chart_one)

After reset, it waits 1 second with no notes. Then it shows three phases, each lasting 1 second for READY/SET/GO. When the GO phase is done, the notes start.

2. Note Pattern (Single + Double Notes)

This chart has 24 events total, the pattern is 4 cycles, each with 3 events:
* 1-2-3&4
* 1-3-2&4
* 3-4-1&2
* 4-2-1&3

Then this 12-event pattern repeats once (24 events total).For each event, chart_two decides if it is a single note (one lane), or a double note (two lanes at the same time). 

3. Spawning and Moving Notes

Every frame, a spawn timer counts frames. Every SPAWN_GAP_FRAMES frames (≈1 second at 60 FPS), it tries to spawn the next event:
* For a single note: activates one lane’s note at row 0.
* For a double note: activates two lanes at row 0 for both lanes.

Notes fall downward by speed_step (note_speed) each frame (1/2/3 rows) until they go offscreen, then that lane becomes inactive.

4. Hit Detection

There are two types of hits:
* Single notes if a note is active, not hit, not marked as double , overlapping the hit row , and the player presses the correct key that frame. Then it would worth +1 score.
* Double notes for a double note pair (e.g., lanes 3 & 4, or 1 & 2, etc.). Both notes must be active, double, not hit, in the hit window, and both lane keys pressed on the same frame. This makes a double note worth +2 hits / +2 score.

5. Chart Completion

chart_done goes high when all 24 events have been spawned, and all notes in all lanes are inactive. At that point, rhythm_drawer can switch to the end screen.