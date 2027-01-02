## 01. Sieve of Eratosthenes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, calculate and return all primes less than or equal to n using the Sieve of Eratosthenes algorithm.Examples:Input: n = 10

#### Examples

##### Example 1

- **Output:**
```text
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31]
```
- **Explanation:** Prime numbers less than equal to 35 are 2, 3, 5, 7, 11, 13, 17, 19, 23, 29 and 31.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n*log(log(n)))
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-02 19:27:41
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def sieve(self, n: int) -> list[int]:
        if n < 2:
            return []
        is_prime = [True] * (n + 1)
        is_prime[0] = is_prime[1] = False
        i = 2
        while i * i <= n:
            if is_prime[i]:
                for j in range(i * i, n + 1, i):
                    is_prime[j] = False
            i += 1
        return [i for i in range(2, n + 1) if is_prime[i]]
```

*Generated on: 02/01/2027, 19:28:06*