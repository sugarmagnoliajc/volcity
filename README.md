# Volcity - City Simulation Game
A simple text-based city simulation game, similar to SimCity.

A precompiled .exe is included, but otherwise:

1. compile with command "g++ -o volcity volcity.cpp"

2. run with "./volcity"

## User Manual:
All game input and output is done in the command line. 'h' can be entered at any point of the game to list commands.


Most actions autiomatically advance time and print the updated board.

#### Detailed Command List:
'h' - Help: Print a list of commands

'w' - Wait: Advance day, population and money change depending on happiness

't' - Total Stats: Print information about your city, including population, money...

'i i j' - Info: Detailed information about tile (i,j)  

'b i j' - Edit: New building or upgrade existing on tile (i,j)"   

'd' i j - Destroy: Remove any existing buildings on tile (i,j)   

'e' - Expand: Increase board size (purchase more land)

's' - Save: Will ask for a save file name, then save board state to that file 

'q' - Quit: Exit game

### Known bugs:
None.
