## 01. Squares in n*n Chessboard

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/squares-in-nn-chessboard1801/1?source=explore)

### Problem Description

**Task:** Given a number n, find the total number of squares in a n * n chessboard.Examples:Input: n = 1

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** A 2 * 2 chessboard has 5 squares. 1 * 1 size 4 squares and a 2 * 2 size.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-09 14:38:21
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def squaresInChessBoard(self, n: int) -> int:
        # code here
        return n * (n+1)*(2*n+1)//6
```

*Generated on: 09/12/2026, 14:38:53*