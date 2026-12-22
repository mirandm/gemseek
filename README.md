# Gemseek

A logic puzzle: find the hidden gems.

- One gem per color
- One gem per row and column
- Gems never touch, not even diagonally

Play: https://mirandm.github.io/gemseek/

Or open `index.html` in a browser. No build, no dependencies, works offline.

**Controls:** tap a cell to cycle ✕ → gem → empty; drag to paint or erase ✕. Keyboard: arrows and Enter.

Boards run from 6×6 to 10×10. Levels are generated from the level number, and every puzzle has exactly one solution.

**Difficulty** is the hardest reasoning step a level needs, on any board size:

- Easy: some row, column or color always has just one possible cell left
- Medium: you also have to rule out cells that would leave a row, column or color with no place for its gem
- Hard: you also have to combine several colors that share the same rows or columns

No level needs guessing.

Progress is saved in the browser.
