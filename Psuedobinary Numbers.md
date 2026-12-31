## 01. Psuedobinary Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/pseudo2003/1?source=explore)

### Problem Description

**Task:** Given an integer n, represent it as the sum of the minimum possible number of pseudo-binary numbers. Return the list of those pseudo-binary numbers in non-increasing order.
A pseudo-binary number is a positive integer whose decimal representation contains only the digits 0 and 1. For example: 0, 1, 10, 11, 100, 101, 110 etc.

#### Examples

##### Example 1

- **Input:**
```text
n = 31
```
- **Output:**
```text
[11, 10, 10]
```
- **Explanation:** 31 = 11 + 10 + 10. All three are pseudo-binary numbers and this is the minimum count of terms needed.

##### Example 2

- **Input:**
```text
n = 12
```
- **Output:**
```text
[11, 1]
```
- **Explanation:** 12 = 11 + 1. Both are pseudo-binary numbers and this is the minimum count of terms needed.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:24:31
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def minPseudoBinary(self, n):
        res = []
        while n > 0:
            m = 0
            place = 1
            t = n
            while t > 0:
                if t % 10:
                    m += place
                t //= 10
                place *= 10
            res.append(m)
            n -= m
        return res
```

*Generated on: 31/12/2026, 06:24:56*