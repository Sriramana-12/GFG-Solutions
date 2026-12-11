## 01. python solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/series-gp4646/1?source=explore)

### Problem Description

**Task:** Given three integers a, r, and n,
a is the first term of a Geometric Progression (GP),
r is the common ratio.
n is the position of the term.
Your task is to calculate the n-th term of the GP. Since the result can be very large, return the answer modulo 1000000007 (i.e. 10⁹+ 7).

#### Examples

##### Example 1

- **Input:**
```text
a = 2, r = 2, n = 4
```
- **Output:**
```text
16
```
- **Explanation:** The GP series is 2, 4, 8, 16, 32,... in which 16 is the 4th term.

##### Example 2

- **Input:**
```text
a = 4, r = 3, n = 3
```
- **Output:**
```text
36
```
- **Explanation:** The GP series is 4, 12, 36, 108,... in which 36 is the 3rd term.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-11 13:59:19
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nthTerm(self, a, r, n):
        # code here
        MOD = 1000000007
        return (a * pow(r, n - 1, MOD)) % MOD
```

*Generated on: 11/12/2026, 14:01:29*