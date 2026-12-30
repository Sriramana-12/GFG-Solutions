## 01. Most Optimal DP Approach using Tabulation! - Java

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/tribonacci-number/1?source=explore)

### Problem Description

**Task:** Given a number n, find the n-th Tribonacci number T_n. Tribonacci Numbers are defined as T_n+3 = T_n + T_n+1 + T_n+2 for n >= 0 with base cases T_0 = 0, T_1 = 1, T_2 = 1.Examples :Input: 4

#### Examples

##### Example 1

- **Output:**
```text
149
```
- **Explanation:** T_3 = 0 + 1 + 1 = 2, T_4 = 1 + 1 + 2 = 4Input: n = 25

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 06:50:21
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nthTribonacci(self, n: int) -> int:
        # code here
        if n==0:
            return 0
        if n<3:
            return 1
        a,b,c=0,1,1
        for _ in range(3,n+1):
            a,b,c=b,c,a+b+c
        return c
```

*Generated on: 30/12/2026, 06:50:48*