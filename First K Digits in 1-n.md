## 01. First K Digits in 1/n

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-k-digits2512/1?source=explore)

### Problem Description

**Task:** Given two integers n and k, find the first k digits that appear after the decimal point in the decimal representation of the fraction 1 / n. Return the digits as a string without the decimal point.

#### Examples

##### Example 1

- **Input:**
```text
n = 3, k = 3
```
- **Output:**
```text
333
```
- **Explanation:** 1/3 = 0.33333, so after point, 3 digits are 3 3 and 3.

##### Example 2

- **Input:**
```text
n = 50, k = 4
```
- **Output:**
```text
0200
```
- **Explanation:** 1/50 = 0.020000, so after point, 4 digits are 0, 2, 0 and 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(k)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:26:36
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def kdigits(self, n, k):
        res = []
        rem = 1
        for _ in range(k):
            rem *= 10
            res.append(str(rem // n))
            rem %= n
        return ''.join(res)
```

*Generated on: 31/12/2026, 06:27:02*