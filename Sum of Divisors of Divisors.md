## 01. Sum of Divisors of Divisors

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-sum-of-divisors5636/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, find the sum of divisors of all the divisors of n.Examples:Input: n = 54

#### Examples

##### Example 1

- **Output:**
```text
28
```
- **Explanation:** The divisors of 10 are 1, 2, 5 and 10. Their respective sums of divisors are 1, 3, 6 and 18. Therefore, the required sum is 1 + 3 + 6 + 18 = 28.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:40:31
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def sumOfDivisors(self, n: int) -> int:
        def sigma(m):
            s = 0
            i = 1
            while i * i <= m:
                if m % i == 0:
                    s += i
                    if i != m // i:
                        s += m // i
                i += 1
            return s

        total = 0
        for d in range(1, n + 1):
            if n % d == 0:
                total += sigma(d)
        return total
```

*Generated on: 26/12/2026, 05:41:00*