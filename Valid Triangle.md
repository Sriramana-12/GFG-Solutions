## 01. Valid Triangle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/valid-triangle--121441/1?source=explore)

### Problem Description

**Task:** Given the three sides of a triangle a, b, and c. Check whether the triangle is valid or not.Examples:Input: a = 8, b = 15, c = 17Output: ValidInput: a = 3, b = 6, c = 9Output: Invalid

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 06:32:39
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def checkValidity(self, a: int, b: int, c: int) -> bool:
        # code here
        return a+b>c and b+c>a and c+a>b
```

*Generated on: 30/12/2026, 06:33:28*