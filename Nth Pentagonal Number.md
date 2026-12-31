## 01. Nth Pentagonal Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-pentagonal-number3721/1?source=explore)

### Problem Description

**Task:** Given an integer n, find the nth Pentagonal number. The n’th pentagonal number P_n is the number of distinct dots in the outlines of regular pentagons with sides up to n dots, when the pentagons are overlaid so that they share one vertex. The first few pentagonal numbers are 1, 5, 12, 22, 35 and so on. The visual representation of first five pentagonal numbers. (See the image below) Examples :Input: n = 1

#### Examples

##### Example 1

- **Output:**
```text
12
```
- **Explanation:** See the diagram above.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:38:47
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def getNthPentagonalNum(self, n):
        return n * (3 * n - 1) // 2
```

*Generated on: 31/12/2026, 06:39:12*