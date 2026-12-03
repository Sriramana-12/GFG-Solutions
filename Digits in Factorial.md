## 01. Digits in Factorial

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/digits-in-factorial/1)

### Problem Description

**Task:** Given an integer n, find the number of digits in the value of n factorial. Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
199
```
- **Explanation:** The number of digits in 120! is 199

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-03 14:28:00
- **Status:** Correct
- **Marks:** 2

```python
import math

class Solution:
    def digitsInFactorial(self, n):
        if n <= 1:
            return 1

        x = (n * math.log10(n / math.e)
             + math.log10(2 * math.pi * n) / 2)

        return int(math.floor(x)) + 1
```

*Generated on: 03/12/2026, 14:28:38*