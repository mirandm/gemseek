# Gemseek

A logic puzzle: find the hidden gems.

- One gem per color
- One gem per row and column
- Gems never touch, not even diagonally

Play: https://mirandm.github.io/gemseek/

**On iPhone:** open the link in Safari, tap Share, then "Add to Home Screen". The app opens full screen and works offline after the first start.

Or open `index.html` in a browser. No build, no dependencies.

**Controls:** tap a cell to cycle ✕ → gem → empty; drag to paint or erase ✕. Keyboard: arrows and Enter.

**Hint** makes the next logical step and says why. Solid frames mark the cells it changed, dashed frames the cells that explain it. It points out mistakes first.

**Auto ✕** crosses out the cells that your placed gems rule out. Turn it off to cross them out yourself.

Board size and difficulty grow as you play:

| Levels | Board | Difficulty |
|---|---|---|
| 1-5 | 6×6 | Easy |
| 6-10 | 7×7 | Easy |
| 11-15 | 7×7 | Medium |
| 16-20 | 8×8 | Medium |
| 21-25 | 9×9 | Medium |
| 26-30 | 9×9 | Hard |
| 31 and up | 10×10 | Hard |

Levels are generated from the level number, and every puzzle has exactly one solution.

**Difficulty** is the hardest reasoning step a level needs:

- Easy: some row, column or color always has just one possible cell left
- Medium: you also have to rule out cells that would leave a row, column or color with no place for its gem
- Hard: you also have to combine several colors that share the same rows or columns

No level needs guessing.

Progress is saved in the browser.
