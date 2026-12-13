## 01. Palindrome Binary

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/palindrome-numbers0942/1?source=explore)

### Problem Description

**Task:** Given an integer n, determine whether its binary representation forms a palindrome. Return true if the binary representation of n is a palindrome; otherwise, return false.Note: A binary representation is considered a palindrome if it reads the same forward and backward.Examples:Input: n = 17Output: true

#### Examples

##### Example 1

- **Explanation:** Binary representation of 16 is (10000)2, which is not a palindrome.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:30:02
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isBinaryPalindrome(self, n: int) -> bool:
        binary = bin(n)[2:]
        return binary == binary[::-1]
```

*Generated on: 13/12/2026, 09:30:30*