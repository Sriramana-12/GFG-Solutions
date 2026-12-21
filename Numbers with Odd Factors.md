## 01. Numbers with Odd Factors

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-odd-factors0844/1?source=explore)

### Problem Description

**Task:** Given an integer n, count the numbers having an odd number of factors from 1 to n (inclusive).

#### Examples

##### Example 1

- **Input:**
```text
n = 5
```
- **Output:**
```text
2
```
- **Explanation:** The numbers from 1 to 5 with an odd number of factors are 1 and 4. 1 has 1 factor: [1] 4 has 3 factors: [1, 2, 4]Hence, the count is 2.

##### Example 2

- **Input:**
```text
n = 1
```
- **Output:**
```text
1
```
- **Explanation:** 1 has exactly one factor, [1], which is odd. Therefore, the count is 1

#### Constraints

- **1.** `0 ≤ n ≤ 10⁹`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 05:56:41
- **Status:** Correct
- **Marks:** 2

```python
import math
class Solution:
    def count (self, n):
        # code here
        return math.isqrt(n)
```

*Generated on: 21/12/2026, 05:57:15*