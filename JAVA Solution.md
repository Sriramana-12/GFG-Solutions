## 01. JAVA Solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-rotations-to-unlock-a-circular-lock1001/1?source=explore)

### Problem Description

**Task:** Given two positive integers r and d of the same length, representing the current and desired lock configurations, respectively, where each digit corresponds to a circular ring numbered from 0 to 9, find the minimum number of rotations required to transform r into d.In one operation, a ring can be rotated by one position either clockwise or anticlockwise.The rings are circular, so 9 wraps to 0 and 0 wraps to 9.Examples:Input: r = 222, d = 333

#### Examples

##### Example 1

- **Output:**
```text
8
```
- **Explanation:** The minimum rotations required for the corresponding digit pairs (2, 5), (3, 4), (4, 3), and (5, 2) are 3, 1, 1, and 3, respectively. Therefore, the minimum total rotations required are 3 + 1 + 1 + 3 = 8.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log r)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:29:05
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def rotationCount(self, r: int, d: int) -> int:
        a, b = str(r), str(d)
        total = 0
        for x, y in zip(a, b):
            diff = abs(int(x) - int(y))
            total += min(diff, 10 - diff)
        return total
```

*Generated on: 26/12/2026, 05:29:32*