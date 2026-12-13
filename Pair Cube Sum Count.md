## 01. Pair Cube Sum Count

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/pair-cube-count4132/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, count all pairs of ‘a’( >= 1) and ‘b’( >= 0) that satisfy the condition a^3 + b^3 = n.Examples :Input: n = 9

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** There is only one solution: (a = 3, b = 0).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(cbrt(N))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:44:55
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def pairCubeCount(self, n: int) -> int:
        count = 0
        a = 1

        while a * a * a <= n:
            remainder = n - a * a * a

            # Check whether remainder is a perfect cube
            b = round(remainder ** (1 / 3))
            if b * b * b == remainder:
                count += 1

            a += 1

        return count
```

*Generated on: 13/12/2026, 09:45:32*