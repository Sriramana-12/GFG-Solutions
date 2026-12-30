## 01. Max Adjacent Diff Sum of Permutation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-sum-difference2545/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, consider all permutations of integers from 1 to n. The difference sum of a permutation is defined as the sum of absolute differences between every pair of adjacent elements. Find the maximum possible difference sum among all permutations.Examples:Input: n = 2

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** The permutation [1, 3, 2] gives |1 - 3| + |3 - 2| = 2 + 1 = 3, while permutations like [1, 2, 3] give only 2, no permutation can exceed 3, so the maximum difference sum is 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 06:52:11
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def maxDiff(self, n):
        if n == 1:
            return 0
        return n * (n - 1) // 2 - 1 + n // 2
```

*Generated on: 30/12/2026, 06:52:35*