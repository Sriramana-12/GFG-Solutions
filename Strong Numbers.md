## 01. Strong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strong-numbers4336/1?source=explore)

### Problem Description

**Task:** A Strong Number is a number whose value is equal to the sum of the factorials of its digits.Given a positive integer n, find if it is a Strong Number.Examples:Input: 145

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The sum of the factorials of its digits is: 1! + 4! + 5! = 1 + 24 + 120 = 145. Since the sum equals the original number, 145 is a Strong Number.

##### Example 2

- **Input:**
```text
5314
```
- **Output:**
```text
false
```
- **Explanation:** The sum of the factorials of its digits is not equal to 5314. Therefore, it is not a Strong Number.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:57:56
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isStrong(self, n: int) -> bool:
        if n == 0:
            return False

        factorial = [1] * 10
        for i in range(1, 10):
            factorial[i] = factorial[i - 1] * i

        original = n
        digit_sum = 0

        while n > 0:
            digit_sum += factorial[n % 10]
            n //= 10

        return digit_sum == original
```

*Generated on: 13/12/2026, 09:58:40*