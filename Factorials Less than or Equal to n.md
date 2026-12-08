## 01. Factorials Less than or Equal to n

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-all-factorial-numbers-less-than-or-equal-to-n3548/1?source=explore)

### Problem Description

**Task:** Given a number n, return the list of all factorial numbers less than or equal to n, in increasing order. A factorial number is the factorial of a positive integer, such as 1, 2, 6, 24 and 120.Examples:Input: n = 3

#### Examples

##### Example 1

- **Output:**
```text
1 2 6
```
- **Explanation:** The factorial numbers 1, 2 and 6 are at most 6, but the next one, 24, is greater than 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-08 15:14:51
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def factorialNumbers(self, n):
        
        # code here
        fact = 1
        i =1
        result = []
        while fact<=n:
            result.append(fact)
            i+=1
            fact*=i
        return result
```

*Generated on: 08/12/2026, 15:15:22*