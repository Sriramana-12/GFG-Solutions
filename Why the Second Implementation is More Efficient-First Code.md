## 01. Why the Second Implementation is More Efficient?First Code

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/fibonacci-sum1423/1?source=explore)

### Problem Description

**Task:** Given a number positive number n, find the value of f_0 + f_1 + f_2 +... + f_N where f_i indicates ith Fibonacci number. Remember that f_0 = 0, f_1 = 1, f_2 = 1, f_3 = 2, f_4 = 3, f_5 = 5, Since the answer can be very large, the answer takes modulo with 10⁹ + 7 and returned.Examples:Input: n = 3

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** 0 + 1 + 1 + 2 = 4

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
7
```
- **Explanation:** 0 + 1 + 1 + 2 + 3 = 7

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-02 19:23:53
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def fibSum(self, n):
        MOD = 10**9 + 7

        def fib(k):
            # returns (F(k), F(k+1))
            if k == 0:
                return (0, 1)
            a, b = fib(k >> 1)
            c = a * ((2 * b - a) % MOD) % MOD
            d = (a * a + b * b) % MOD
            if k & 1:
                return (d, (c + d) % MOD)
            return (c, d)

        return (fib(n + 2)[0] - 1) % MOD
```

*Generated on: 02/01/2027, 19:24:22*