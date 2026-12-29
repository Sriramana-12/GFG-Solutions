## 01. Euler Totient Function

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-totient-function4604/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, find its Euler Totient Function (ETF) Φ(n), which represents the number of integers from 1 to n (inclusive) that are relatively prime to n.Note: Two integers are relatively prime if their Greatest Common Divisor (GCD) is 1.Examples:Input: n = 11

#### Examples

##### Example 1

- **Output:**
```text
8
```
- **Explanation:** The integers 1, 3, 5, 7, 9, 11, 13 and 15 are relatively prime to 16.Input: n = 1Output: 1Explanation: Since GCD(1, 1) = 1, the only integer relatively prime to 1 in the given range is 1 itself.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 05:38:03
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def etf(self, n: int) -> int:
        result = n
        p = 2
        while p * p <= n:
            if n % p == 0:
                while n % p == 0:
                    n //= p
                result -= result // p
            p += 1
        if n > 1:
            result -= result // n
        return result
```

*Generated on: 29/12/2026, 05:38:27*