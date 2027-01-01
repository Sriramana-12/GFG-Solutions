## 01. Repeating GCD

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/repeating-gcd4659/1?source=explore)

### Problem Description

**Task:** Given three integers n, x, and y. Let a be the number formed by repeating n exactly x times consecutively, and let b be the number formed by repeating n exactly y times consecutively. Find the GCD(a, b).Note: The answer is guaranteed to fit in a 32-bit signed integer.Examples:Input: n = 1, x = 1, y = 1

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** Repeating 1 exactly once forms a = 1 and b = 1. Therefore, GCD(1, 1) = 1.

##### Example 2

- **Input:**
```text
n = 2, x = 2, y = 3
```
- **Output:**
```text
2
```
- **Explanation:** Repeating 2 twice forms a = 22, and repeating it three times forms b = 222. The greatest common divisor of 22 and 222 is 2, so the answer is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d * gcd(x, y)) where k = gcd(x, y) d = number of digits in nAuxiliary Space: O(d *gcd(x, y)) where k = gcd(x, y) d = number of digits in n
- **Expected Auxiliary Space Complexity:** O(d *gcd(x, y)) where k = gcd(x, y) d = number of digits in n

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 11:48:36
- **Status:** Correct
- **Marks:** 2

```python
from math import gcd
class Solution:
    def findGcd(self, n, x, y):
        # code here
        g=gcd(x,y)
        return int(str(n)*g)
```

*Generated on: 01/01/2027, 11:49:04*