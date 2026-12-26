## 01. bwahahahahah

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/modular-multiplication/1?source=explore)

### Problem Description

**Task:** Given three integers a, b, and M, perform modular multiplication and return (a × b) % M, where % denotes the modulo operation.Examples:Input: a = 5, b = 3, M = 11Output: 4Explanation: a × b = 5 × 3 = 15, 15 % 11 = 4, so the result is 4.Input: a = 12, b = 15, M = 7Output: 5Explanation: a × b = 12 × 15 = 180, 180 % 7 = 5, so the result is 5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:42:44
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def modmul(self, a, b, M):
        # code here
        return (a*b)%M
```

*Generated on: 26/12/2026, 05:43:28*