# RecursiveSudoku

A recursive backtracking Sudoku solver written in Python.

## How It Works
1. **Find an empty cell (`0`):** Scan the 9×9 board for the next unfilled position.
2. **Base Case:** If no empty cells remain, the board is validly solved—return `True`.
3. **Recursive Step:** Try digits `1–9`. If a digit is valid (not already in the same row, column, or 3×3 box), place it and recursively call `solve(board)`.
4. **Backtrack:** If the recursive call hits a dead end and returns `False`, reset the cell back to `0` and try the next digit.

## Why Recursion Over Iteration?
- **Natural backtracking:** Sudoku is a tree search with dead ends. Recursion uses the call stack to automatically remember every previous cell and candidate digit—when a branch fails, returning `False` cleanly unwinds to the last decision point.
- **Cleaner state management:** An iterative solution would require manually maintaining an explicit stack of `(row, col, next_digit)` states, making the code harder to read and more error-prone.
- **Bounded depth:** A standard 9×9 board has at most 81 empty cells, so recursion depth is strictly capped at 81—well below Python's recursion limit.

## Complexity
- **Time:** $O(9^k)$ worst case, where $k$ is the number of empty cells (pruned heavily in practice by validity checks).
- **Space:** $O(k)$ for the recursion call stack (at most 81 frames).

## Usage
```python
from sudoku_solver import solve

board = [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9],
]

solve(board)
