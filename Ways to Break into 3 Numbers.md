## 01. Ways to Break into 3 Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/break-a-number5913/1?source=explore)

### Problem Description

**Task:** Given a number n, break it into 3 whole numbers such that they sum up to the original number and find the number of ways to do so. Since this number can be very large, return it modulo 10⁹+7.

#### Examples

##### Example 1

- **Input:**
```text
n = 2
```
- **Output:**
```text
6
```
- **Explanation:** Possible ways to break the number: 0 + 0 + 2 = 2 0 + 2 + 0 = 2 2 + 0 + 0 = 2 0 + 1 + 1 = 2 1 + 1 + 0 = 2 1 + 0 + 1 = 2

##### Example 2

- **Input:**
```text
n = 3
```
- **Output:**
```text
10
```
- **Explanation:** Possible ways to break the number: 0 + 0 + 3 = 3 0 + 3 + 0 = 3 3 + 0 + 0 = 3 0 + 1 + 2 = 3 0 + 2 + 1 = 3 1 + 0 + 2 = 3 1 + 2 + 0 = 3 2 + 0 + 1 = 3 2 + 1 + 0 = 3 1 + 1 + 1 = 3

#### Constraints

- **1.** `1 ≤ n ≤ 10⁹`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 21:04:23
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def waysToBreakNumber(self, n: int) -> int:
        MOD = 10**9 + 7
        return ((n + 1) * (n + 2) // 2) % MOD
```

*Generated on: 23/12/2026, 21:04:49*