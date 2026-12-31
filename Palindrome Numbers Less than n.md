## 01. Palindrome Numbers Less than n

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/generate-all-palindromic-numbers-less-than-n3251/1?source=explore)

### Problem Description

**Task:** Given an integer n, count the number of positive palindromic numbers strictly less than n.
A number is palindromic if it reads the same from left to right and right to left.

#### Examples

##### Example 1

- **Input:**
```text
n = 12
```
- **Output:**
```text
10
```
- **Explanation:** The palindromic numbers less than 12 are: 1 2 3 4 5 6 7 8 9 11

##### Example 2

- **Input:**
```text
n = 104
```
- **Output:**
```text
19
```
- **Explanation:** The 19 palindrome numbers are 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 22, 33, 44, 55, 66, 77, 88, 99 and 101.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:22:10
- **Status:** Correct
- **Marks:** 2

```python
class Solution:

    def countPalindromes(self, n):
        """code here"""
        if n <= 1:
            return 0
        m = n - 1                      
        s = str(m)
        L = len(s)

       
        total = 0
        for d in range(1, L):
            total += 9 * 10 ** ((d - 1) // 2 + (d - 1) % 2 * 0 + 0) if False else 9 * 10 ** ((d + 1) // 2 - 1)

        
        half = (L + 1) // 2
        prefix = int(s[:half])
        total += prefix - 10 ** (half - 1)   

       
        left = s[:half]
        right = left[:L // 2][::-1]
        if int(left + right) <= m:
            total += 1
        return total
```

*Generated on: 31/12/2026, 06:22:36*