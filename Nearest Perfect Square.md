## 01. Nearest Perfect Square

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/are-you-perfect4926/1?source=explore)

### Problem Description

**Task:** Given an integer n, determine the nearest perfect square and compute the absolute difference between n and that perfect square."Examples: Input: n = 25Output: [25, 0]

#### Examples

##### Example 1

- **Explanation:** The closest perfect square to 86 is 81.Thus, the absolute difference between them is 86 - 81 = 5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-24 20:50:49
- **Status:** Correct
- **Marks:** 2

```python
import math

class Solution:
    def squareDifference(self, n):
        r = math.isqrt(n)
        low = r * r
        high = (r + 1) * (r + 1)
        if n - low <= high - n:
            return [low, n - low]
        return [high, high - n]
```

*Generated on: 24/12/2026, 20:51:24*