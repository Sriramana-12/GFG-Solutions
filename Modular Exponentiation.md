## 01. Modular Exponentiation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/modular-exponentiation-for-large-numbers5537/1?source=explore)

### Problem Description

**Task:** Given three integers x, n, and M, compute x^n % M, i.e., the remainder when x raised to the power n is divided by M.Examples:Input: x = 3, n = 2, M = 4

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 3² % 4 = 9 % 4 = 1.

##### Example 2

- **Input:**
```text
x = 2, n = 6, M = 10
```
- **Output:**
```text
4
```
- **Explanation:** 2⁶ % 10 = 64 % 10 = 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-02 19:26:36
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def powMod(self, x: int, n: int, M: int) -> int:
        result = 1
        x %= M
        while n > 0:
            if n & 1:
                result = result * x % M
            x = x * x % M
            n >>= 1
        return result % M
```

*Generated on: 02/01/2027, 19:27:01*