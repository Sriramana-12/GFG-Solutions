## 01. GCD of Fibonacci Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/gcd-and-fibonacci-numbers4351/1?source=explore)

### Problem Description

**Task:** Given two positive integers m and n, find the greatest common divisor of Fib(m) and Fib(n), where Fib(x) denotes the x-th Fibonacci number.The Fibonacci sequence is defined as:Fib(0) = 0Fib(1) = 1Fib(x) = Fib(x - 1) + Fib(x - 2), for x > 1Return the GCD of Fib(m) and Fib(n).Note: Since the answer can be very large, return the result modulo 10⁹ + 7.Examples:Input: m = 3, n = 6

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** Fib(7) = 13, Fib(8) = 21, then GCD(13, 21) = 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(min(m, n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 07:10:24
- **Status:** Correct
- **Marks:** 2

```python
from math import gcd

class Solution:
    def fibGcd(self, m, n):
        MOD = 10**9 + 7
        g = gcd(m, n)
        a, b = 0, 1
        for _ in range(g):
            a, b = b, (a + b) % MOD
        return a
```

*Generated on: 30/12/2026, 07:10:48*