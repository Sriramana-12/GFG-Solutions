## 01. Sum of Pair Products

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-product-of-all-pairs0927/1?source=explore)

### Problem Description

**Task:** Given an array arr[], calculate the sum of products of all unordered pairs. Return the answer modulo 10⁹ + 7.Examples:Input: arr[] = [1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** No pairs in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 06:25:02
- **Status:** Correct
- **Marks:** 2

```python
class Solution:

    def productOfPairs(self, arr):
        """code here"""
        mod=10**9+7
        s=sum(arr)
        sq=sum(x*x for x in arr)
        return ((s * s - sq) // 2) % mod
```

*Generated on: 21/12/2026, 06:26:53*