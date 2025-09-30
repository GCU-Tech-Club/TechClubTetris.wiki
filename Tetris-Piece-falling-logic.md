# Logic for piece falling
At the core, shifting a piece (down, left, right) follows the same check–then–apply cycle:

## 1. Represent the Piece and Board
The board is typically a 2D grid (array of rows and columns).
A piece is a set of block coordinates relative to its top-left “anchor.” Example:
[(0,0), (1,0), (0,1), (1,1)] → a square piece.


To place a piece on the board, you translate its local coordinates by its current board position.

Local vs. Board Coordinates
Local coordinates: define the piece’s shape (e.g., [(0,0),(0,1),(1,1)]).
Board position: where the piece’s origin (0,0) is placed on the board, e.g. (5,3).
Translation Formula
global_x = local_x + board_x
global_y = local_y + board_y
Example:
Local (0,1) → Board (5,4) if origin is at (5,3).

## 2. Attempt the Shift
When moving the piece (e.g., DOWN by 1 row):
Calculate the piece’s new coordinates by adding the shift vector:
DOWN: (x, y+1)
Check if all new coordinates are valid.

## 3. Validation (Collision Detection)
Inside bounds check: No part of the piece can move outside the board boundaries.
Empty cell check: No part of the piece can overlap with already locked blocks.
If both conditions pass → update the piece’s position.
If not →
For DOWN: piece cannot move further, so it locks into place.

## 4. Locking the Piece
When DOWN movement fails:
The piece’s coordinates are written into the board grid as “occupied.”
Then, the next piece is spawned at the top.
Optional: apply lock delay so the user can still rotate/shift briefly after touching the ground.



# How to implement the timer and speed-up functionality
## 1. Core Concept
Every piece has:
A position on the board (x,y).
A shape defined in local coordinates (relative to that position).
To make a piece fall, you periodically move it one row down (y + 1). The timing of this move depends on the game’s falling speed.
## 2. Use a Single Game Loop (Heartbeat)
Instead of starting and stopping timers for every speed change, run one continuous loop that updates the game regularly.
This loop ticks many times per second (e.g. ~60 times).
On each tick, you measure how much real time has passed since the last tick.
You accumulate this time in a counter.
## 3. Fall Speed Variable
Define a variable for fall speed — the amount of time (in milliseconds) between automatic downward moves.
Example: 1000ms = piece falls once every second.
If the player holds the DOWN key (soft drop), temporarily change this variable to something much smaller (e.g. 50ms).
If the player lets go of DOWN, restore it to normal.
## 4. When to Move the Piece
On each loop tick, add the elapsed time to the accumulator.
When the accumulator ≥ fall speed:
Try to move the piece down one row.
If it can move: update its position.
If it cannot (because it hit the bottom or another piece): lock it into the board and spawn a new piece.
Reset the accumulator to 0.
## 5. Why This Works Well
No timer juggling: you never cancel or restart timers, so no risk of overlapping or “lost” timeouts.
Simple speed changes: just update a variable (fallSpeed). The loop logic stays the same.
Pause and resume: stop or restart the loop without breaking anything.
Extensible: you can later add hard drop, lock delay, or level-based speed increases with the same structure.
## 6. Edge Cases to Watch
Piece reaches bottom: lock it into the board instead of moving further.
Piece collides mid-fall: stop falling and lock.
Player holds DOWN: piece moves faster but still one cell at a time (unless you also implement “hard drop” as a separate input).
Pause: the accumulator should freeze until the game resumes.