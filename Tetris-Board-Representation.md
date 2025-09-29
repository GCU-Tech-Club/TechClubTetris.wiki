# Tetris Board Representation

## Overview 
We will represent the Tetris game with: 
* A static board represented by a 2D array
* A non-static active piece that is only written into the board once it locks


### Board (static)
* A 20x10 2D array
* 0 = Empty
* 1-7 = a block from a tetromino (color/ID)

### Active piece (non-static)
* Fields: 
   * Shape -> 4x4 mask for each rotation
   * rot -> current rotation index (0-3)
   * row, col -> position of the top-left corner of the 4x4 mask on the board
   * id -> integer (1-7) used when locking

