## 01. Modular Inverse

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/modular-multiplicative-inverse-1587115620/1?source=explore)

### Problem Description

**Task:** Given two integers n and m, return the smallest positive integer x such that (n * x) % m = 1, i.e., the modular multiplicative inverse of n under modulo m. If no such integer exists, return -1.

#### Examples

##### Example 1

- **Input:**
```text
n = 3, m = 11
```
- **Output:**
```text
4
```
- **Explanation:** Since (4 × 3) mod 11 = 1, 4 is the modulo inverse of 3 under mod 11.

##### Example 2

- **Input:**
```text
n = 10, m = 17
```
- **Output:**
```text
12
```
- **Explanation:** Since (12*10) mod 17 = 1, 12 is the modulo inverse of 10.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁴¹ ≤ m ≤ 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-09 14:25:49
- **Status:** Correct
- **Marks:** 2

```python
class Solution:    
    def modInverse(self,n,m):
        # code here
        for x in range(1,m):
            if (n*x)%m==1:
                return x
        return -1
```

*Generated on: 09/12/2026, 14:26:24*