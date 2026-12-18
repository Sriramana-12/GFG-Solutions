## 01. Count Numbers Not Divisible by 2–10

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-that-are-not-divisible4541/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, how many integers in the range [1, n] are not divisible by any of the numbers from 2 to 10.Examples:Input: n = 11

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** The numbers are 1, 11, 13, 17, 19, 23 and 29

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-18 06:42:56
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def countNonDivisible(self, n):
        return (n
                - n // 2 - n // 3 - n // 5 - n // 7
                + n // 6 + n // 10 + n // 14 + n // 15 + n // 21 + n // 35
                - n // 30 - n // 42 - n // 70 - n // 105
                + n // 210)
```

*Generated on: 18/12/2026, 06:43:58*