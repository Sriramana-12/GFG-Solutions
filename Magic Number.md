## 01. Magic Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/magic-number4431/1?source=explore)

### Problem Description

**Task:** Given an integer n, find the nth magic number. A magic number is a positive integer that can be represented as the sum of distinct powers of 5. In other words, every power of 5 can be used at most once in the representation.For example:5 = 5¹²⁵ = 5²³⁰ = 5¹ + 5²When all magic numbers are arranged in increasing order, return the nth magic number.Examples:Input: n = 1

#### Examples

##### Example 1

- **Output:**
```text
25
```
- **Explanation:** The magic numbers in increasing order begin as: 5, 25, 30, 125, ... The 2nd magic number is 25.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-28 20:56:52
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nthMagicNo(self, n: int) -> int:
        result = 0
        power = 5
        while n:
            if n & 1:
                result += power
            power *= 5
            n >>= 1
        return result
```

*Generated on: 28/12/2026, 20:58:17*