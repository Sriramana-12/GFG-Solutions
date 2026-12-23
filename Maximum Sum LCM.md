## 01. Maximum Sum LCM

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-sum-lcm3025/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, find the maximum sum of distinct positive integers not exceeding n such that the LCM of all the selected integers is exactly n.

#### Examples

##### Example 1

- **Input:**
```text
n = 2
```
- **Output:**
```text
3
```
- **Explanation:** The distinct numbers you can have are just 1 and 2 and their sum is equal to 3.

##### Example 2

- **Input:**
```text
n = 5
```
- **Output:**
```text
6
```
- **Explanation:** The distinct numbers you can have are just 1 and 5 and their sum is equal to 6.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁸`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 21:08:01
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def maxSumLCM(self, n):
        total = 0
        i = 1
        while i * i <= n:
            if n % i == 0:
                total += i
                if i != n // i:
                    total += n // i
            i += 1
        return total
```

*Generated on: 23/12/2026, 21:08:28*