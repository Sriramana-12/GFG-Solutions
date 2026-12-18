## 01. Express as Consecutive Number Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/consecutive-numbers-for-sum3132/1?source=explore)

### Problem Description

**Task:** Given a number n, find whether n can be expressed as sum of two or more consecutive positive numbers.

#### Examples

##### Example 1

- **Input:**
```text
n = 10
```
- **Output:**
```text
trueExplanation: 10 can be expressesd as 1 + 2 + 3 + 4.
```

##### Example 2

- **Input:**
```text
n = 8
```
- **Output:**
```text
falseExplanation: 8 can't be expressesd sum of two or more consecutive numbers.
```

##### Example 3

- **Input:**
```text
n = 24
```
- **Output:**
```text
trueExplanation: 24 can be expressesd as 7 + 8 + 9.
```

#### Constraints

- **1.** `1 ≤ n ≤ 10⁹`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-18 06:07:24
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isSumOfConsecutive(self, n: int) -> bool:
        # code here
         return (n & (n - 1)) != 0
```

*Generated on: 18/12/2026, 06:07:53*