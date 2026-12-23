## 01. Remainder on Division by 11

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remainder-on-dividing-by-11--170647/1?source=explore)

### Problem Description

**Task:** Given a big positive number s represented as a string, find the value of s mod 11.Examples:Input: s = 1345

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 231456786543567898765 % 11 = 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 20:50:26
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def remainder(self, s: str) -> int:
        rem = 0
        for ch in s:
            rem = (rem * 10 + int(ch)) % 11
        return rem
```

*Generated on: 23/12/2026, 20:50:54*