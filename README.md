We will be creating a game called Minescaper, which is a variation of the famous game - Minesweeper (https://minesweeper.online/). Make sure you have tried Minesweeper! 

Assume that you are an adventurer trapped in a dangerous minefield. The minefield is a grid of hidden explosives. Every safe step you take reveals clues about how many mines surround that cell. 
Using these clues, you must navigate from the starting point (top-left corner) to the ending point (bottom-right corner). 
The rule is simple: DO NOT step on the mine! One wrong step could be your last, but making good use of the revealed clues will increase the chance to survive. 
However, the clues can't fully guarantee that you'll make it out—sometimes you still have to take a gamble, just like in life.

We will approach this step by step, implementing functions to handle different parts of the game. 
By breaking the problem into smaller tasks, you will progressively create a complete Minescaper game that can run in your terminal. Good luck, and watch your step!

## Features

- Deterministic mine board generation for reliable testing
- WASD-based movement with optional diagonal and multi-step moves
- Flag placement to mark suspected mines
- Automatic cascading reveal of zero-adjacent-mine cells
- Clear terminal-based game board rendering
- Optional validation logic to ensure the board is solvable from start to exit

---

## Concepts Demonstrated

- 2D grid representation and coordinate systems
- Boundary and adjacency checking
- Input sanitisation and rule-based parsing
- Flood-fill style expansion for revealing safe zones
- State tracking using sets and tuples
- Separation of game logic and display logic
