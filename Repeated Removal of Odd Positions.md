## 01. Repeated Removal of Odd Positions

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/odd-game5040/1?source=explore)

### Problem Description

**Task:** Given an integer n, consider an array containing numbers from 1 to n. In each iteration, remove all elements present at odd positions using 1-based indexing. Continue this process until only one element remains. Return the last remaining element.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Initial array = [1, 2, 3], After 1st iteration = [2]. So, the answer is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 06:56:52
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def oddGame(self, n):
        return 1 << (n.bit_length() - 1)
```

*Generated on: 30/12/2026, 06:57:17*