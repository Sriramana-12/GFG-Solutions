## 01. Kaprekar Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kaprekar-number1051/1?source=explore)

### Problem Description

**Task:** A Kaprekar number is a number whose square when divided into two parts the sum of those parts is equal to the original number and none of the parts has value 0. Your task is to check if a given number n is Kaprekar number or not.Examples:Input: n = 45

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** Note that we can write 100 as 10 + 0, but 0 is not allowed in any part.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 06:54:42
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isKaprekar(self, n):
        if n == 1:
            return True
        sq = n * n
        p = 10 ** len(str(n))
        left, right = divmod(sq, p)
        return left > 0 and right > 0 and left + right == n
```

*Generated on: 30/12/2026, 06:55:05*