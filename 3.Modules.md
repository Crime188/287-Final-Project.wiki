
# Modules

## FINAL_PROJECT.v

This module controls the sequence of game actions by enabling each instantiated module, waiting for them to finish, and then moving to the next. The sequence of modules is as follows:

1. **SELECTOR**
2. **PIECE_MOVER**
3. **Update the Board State**
4. **BOARD_DRAWER**
5. **Update whose turn it is**

## BOARD_DRAWER.v

This module iterates through memory locations 0-14000, writing values corresponding to each index based on its translation to (x, y) coordinates on the board. The coordinates are indexed from the bottom-left (0, 0), with values increasing as you move left and up. The color of each square is determined by a 3-bit section of the board register.

## PIECE_MOVER.v

This module handles the movement of pieces. It receives the selected and target locations and processes the move according to the rules of checkers. The module follows these steps:
- **Piece Ownership**: It first checks that the selected piece belongs to the current player.
- **Destination Check**: It verifies that the target square is an empty black square.
- **Move Validation**: It checks whether the piece is moving one square or jumping over another piece.
  - **Jumping**: If the move is a jump, the jumped piece is removed, and the moving piece is placed on the target square.
- After completing the move, the module sends a "done" signal, updates the board, and updates the turn indicator.

## SELECTOR.v

This module implements an FSM that processes user input in the following steps:
1. Get the x-coordinate of the selected piece (x1), saving it when the submit signal goes high.
2. Wait for the submit signal to go low.
3. Get the y-coordinate of the selected piece (y1), saving it when the submit signal goes high.
4. Wait for the submit signal to go low.
5. Get the x-coordinate of the target square (x2), saving it when the submit signal goes high.
6. Wait for the submit signal to go low.
7. Get the y-coordinate of the target square (y2), saving it when the submit signal goes high.
8. Wait for the submit signal to go low.
9. Send a "done" signal to notify the higher-level module that x1, y1, x2, and y2 are ready for processing.

## GETSTATUS.v

This module checks the status of a square at a given X-Y board location and outputs the current state of the piece located there.

## THREE_DECIMAL_VALS_W_NEG.v

This module is used to display the current player on the HEX displays.

## VGA_FRAME_DRIVER.v

This module, created by Dr. Jamison, is used in **BOARD_DRAWER** to write the memory to the VGA screen.
