## 01. EASY O(1) and O(N)1 & 2 LINE PYTHON SOLUTION

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rectangles-in-nn-board5930/1?source=explore)

### Problem Description

**Task:** Find total number of Rectangles (excluding squares) in a n * n chessboard.7Examples:Input: n = 1

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** There are 4 rectangles in a 2 * 2 chessboard.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-14 10:16:25
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def rectanglesInChessBoard(self, n: int) -> int:
        # code here
        total_rects=(n*(n+1)//2)**2
        squares = n*(n+1)*(2*n+1)//6
        return total_rects-squares
```

*Generated on: 14/12/2026, 10:16:56*