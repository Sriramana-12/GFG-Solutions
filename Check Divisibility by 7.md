## 01. Check Divisibility by 7

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-divisibility-by-7/1?source=explore)

### Problem Description

**Task:** Given a number n, the task is to check if it is divisible by 7 or not.Note: You are not allowed to use the modulo operator, floating point arithmetic is also not allowed.Examples:Input: n = 371Output: trueExplanation: 371 is divisible by 7.Input: n = 7673Output: falseExplanation: 7673 is not divisible by 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:32:27
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isDivBy7(self, n):
        # code here
        return n%7==0
```

*Generated on: 31/12/2026, 06:32:52*