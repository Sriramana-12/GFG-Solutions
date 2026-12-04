## 01. PYTHON SOLUTION

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/gp-term/1)

### Problem Description

**Task:** Given the first 2 terms a and b of a Geometric Series. The task is to find the n^th term of the series.Examples:Input: a = 2, b = 3, n = 1

#### Examples

##### Example 1

- **Output:**
```text
16
```
- **Explanation:** Common ratio = 2,Hence Fifth term is 1*(2)^(5-1) = 2⁴ = 16 .

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 15:28:46
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
        def termOfGP(self, a, b, n):
            # code here
            r = b//a
            return a*(r**(n-1))
```

*Generated on: 04/12/2026, 15:29:16*