chart_two is the note script for Chart 2. It adds double-hit notes (two lanes at once) on top of the single-note behavior from Chart 1. This module runs a pattern of mixed single and double notes, controls their falling speed, detects single and double hits correctly (double = 2 pulses), handles READY/SET/GO, and asserts chart_done when the entire chart is finished.

1. Start → READY / SET / GO (Just like chart_one)

Waits 1 second with nothing on screen and shows:
* visible_phase = 0 → READY (1 second)
* visible_phase = 1 → SET (1 second)
* visible_phase = 2 → GO (1 second)

Then sets visible_phase = 3 and starts the chart.

2. Note Pattern (Single + Double Notes)

This chart has 24 events total, the pattern is 4 cycles, each with 3 events:
* 1-2-3&4
* 1-3-2&4
* 3-4-1&2
* 4-2-1&3

Then this 12-event pattern repeats once (24 events total).For each event, chart_two decides if it is a single note (one lane), or a double note (two lanes at the same time). It sets:
* ev_laneA and ev_laneB → which lanes
* ev_double → 0 = single, 1 = double

3. Spawning and Moving Notes

Every frame (frame_tick), a spawn timer (spawn_timer_frames) counts frames. Every SPAWN_GAP_FRAMES frames (≈1 second at 60 FPS), it tries to spawn the next event:
* For a single note: activates one lane’s note at row 0 and sets note_doubleX = 0.
* For a double note: activates two lanes at row 0 and sets note_doubleX = 1 for both lanes.

Notes fall downward by speed_step(note_speed) each frame (1/2/3 rows) until they go offscreen, then that lane becomes inactive.

4. Hit Detection

There are two types of hits:
* Single notes if a note is active, not hit, not marked as double (note_doubleX = 0), overlapping the hit row (in_window(note_rowX)), and the player presses the correct key that frame (key_edge[X] = 1). Then note_hitX is set to 1, hit_pulse is asserted for one frame (worth +1 score)
* Double notes for a double note pair (e.g., lanes 3 & 4, or 1 & 2, etc.). Both notes must be active, double, not hit, in the hit window, and both lane keys pressed on the same frame. Then both note_hit flags are set, hit_pulse is asserted once now, extra_hit_pending is set so another pulse is emitted on the next frame. This makes a double note worth +2 hits / +2 score.

5. Chart Completion

chart_done goes high when all 24 events have been spawned, and all notes in all lanes are inactive. At that point, rhythm_drawer can switch to the end screen.