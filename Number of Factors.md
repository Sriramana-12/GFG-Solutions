## 01. Number of Factors

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-factors1435/1?source=explore)

### Problem Description

**Task:** Find the number of factors for a given integer n. Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** 25 has 3 factors 1, 5, 25

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:37:54
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def countFactors(self, n: int) -> int:
        count = 0
        i = 1

        while i * i <= n:
            if n % i == 0:
                count += 1  # divisor i
                if i != n // i:
                    count += 1  # paired divisor n // i
            i += 1

        return count
```

*Generated on: 13/12/2026, 09:38:27*