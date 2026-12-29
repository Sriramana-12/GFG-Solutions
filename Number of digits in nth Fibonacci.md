## 01. Number of digits in nth Fibonacci

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-digits2559/1?source=explore)

### Problem Description

**Task:** Given a number n, find the number of digits in the nth Fibonacci Number.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 5th fibonacci number is 5 which contains only one digit

##### Example 2

- **Input:**
```text
n = 12
```
- **Output:**
```text
3
```
- **Explanation:** 12th fibonacci number is 144 which contains three digits

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 05:42:22
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def noOfDigits(self, n):
        # code here
        if n<2:
            return 1
        f1=0
        f2=1
        for _ in range(2,n+1):
            f1,f2=f2,f1+f2
        return len(str(f2))
```

*Generated on: 29/12/2026, 05:43:16*