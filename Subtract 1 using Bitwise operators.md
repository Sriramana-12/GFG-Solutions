## 01. Subtract 1 using Bitwise operators

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/subtract-1-without-using-arithmetic-operators/1?source=explore)

### Problem Description

**Task:** Given a number n , subtract one from it using bitwise operations.Examples: Input: 12Output: 11Explanation: 12 - 1 = 11Input: -6Output: -7Explanation: -6 - 1 = -7

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:30:08
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def subtractOne(self, x):
        low = x & -x              # isolates the lowest set bit
        return x ^ (low | (low - 1))
```

*Generated on: 31/12/2026, 06:30:34*