## 01. Easy and Compact Solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/cutting-rectangles--170647/1?source=explore)

### Problem Description

**Task:** Given the dimensions l and b of a rectangle, cut it into identical squares of the largest possible side length such that no part of the rectangle remains uncovered.
Return a list containing two integers: the minimum number of squares required and the side length of each square.

#### Examples

##### Example 1

- **Input:**
```text
l = 2, b = 4
```
- **Output:**
```text
[2, 2]
```
- **Explanation:** 2 squares of 2 * 2 dimension.

##### Example 2

- **Input:**
```text
l = 6, b = 3
```
- **Output:**
```text
[2, 3]
```
- **Explanation:** 2 squares of 3 * 3 dimension.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(l, b)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-19 23:01:18
- **Status:** Correct
- **Marks:** 2

```python
from math import gcd

class Solution:
    def minimumSquares(self, l: int, b: int) -> list[int]:
        side = gcd(l, b)
        count = (l * b) // (side * side)
        return [count, side]
```

*Generated on: 19/12/2026, 23:04:24*