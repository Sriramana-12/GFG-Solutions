## 01. Nth Fibonnaci Last Digit

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-nth-fibonnaci3150/1?source=explore)

### Problem Description

**Task:** Given a number n, find the last digit of the nth Fibonacci number. The Fibonacci sequence is a series in which each number is the sum of the previous two numbers, where F(0) = 0, F(1) = 1, and F(n) = F(n-1) + F(n-2) for n >= 2.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** 14th Fibonacci number is 377. It's last digit is 7

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:28:46
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def fib(self, n: int) -> int:
        if n <= 1:
            return n

        a, b = 0, 1
        for _ in range(2, n + 1):
            a, b = b, (a + b) % 10

        return b
```

*Generated on: 13/12/2026, 09:29:26*