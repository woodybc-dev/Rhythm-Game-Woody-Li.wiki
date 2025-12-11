This module is the note script for Chart 1. chart_one is a timed script that spawns a fixed 4-lane single-note pattern, moves the notes down at the selected speed, detects hits in the judgment window, and signals when the chart is finished.

1. Start, Then READY / SET / GO

After reset, it waits 1 second with no notes. Then it shows three phases, each lasting 1 second for READY/SET/GO (visible phase changes from 0-2 for each). When the GO phase is done, the notes start.

2. Note Pattern (What Lanes Are Used)

chart_one plays 32 single notes in a fixed pattern.

First 16 notes:
* 1st cycle: lanes 1, 2, 3, 4
* 2nd cycle: lanes 1, 2, 3, 4
* 3rd cycle: lanes 4, 3, 2, 1
* 4th cycle: lanes 4, 3, 2, 1

Then the same 16-note pattern repeats (total 32 events). Each event chooses a lane based on event_index.

3. Spawning Notes Over Time

Uses a frame counter and frame_tick (once per frame). Every SPAWN_GAP_FRAMES frames (≈1 second at 60 FPS), it tries to spawn the next note. A note is spawned at the top (row = 0) in the chosen lane if that lane is free (no active note).

4. Moving the Notes Down

Every frame (while the chart is running), if a lane is active, its note_rowX increases by speed_step (note_speed):
* 1× speed → move 1 row/frame
* 2× speed → move 2 rows/frame
* 3× speed → move 3 rows/frame

When a note reaches the bottom area, it is turned off, so it disappears.

5. Hit Detection (Single Notes)

For each lane, check if the note is active or not hit yet. Vertically overlapping the hit row. And the player just pressed that lane.

6. Chart End

event_index goes from 0 to 31 (32 total notes). chart_done becomes 1 when all 32 notes have been spawned, and no lane has an active note anymore. This tells rhythm_drawer to switch to the end screen.