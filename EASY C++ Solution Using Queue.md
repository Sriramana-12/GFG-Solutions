## 01. EASY C++ Solution Using Queue

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/jumping-numbers3805/1?source=explore)

### Problem Description

**Task:** Given a positive number, n, find the largest Jumping Number that is smaller than or equal to x.
A number is called a Jumping Number if all adjacent digits in it differ by only 1.
All single-digit numbers are considered as Jumping Numbers.
For example, 7, 898, 7 and 4343456 are Jumping numbers but 796, 677, and 89098 are not.

#### Examples

##### Example 1

- **Input:**
```text
n = 10
```
- **Output:**
```text
10
```
- **Explanation:** 10 is the largest Jumping Number possible for x = 10.

##### Example 2

- **Input:**
```text
n = 50
```
- **Output:**
```text
45
```
- **Explanation:** 45 is the largest Jumping Number possible for X = 50.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 05:53:02
- **Status:** Correct
- **Marks:** 4

```python
from collections import deque

class Solution:
    def jumpingNums(self, n):
        if n < 10:
            return n
        best = 0
        q = deque(range(1, 10))
        while q:
            x = q.popleft()
            if x > n:
                continue
            best = max(best, x)
            d = x % 10
            if d > 0:
                q.append(x * 10 + d - 1)
            if d < 9:
                q.append(x * 10 + d + 1)
        return best
```

*Generated on: 29/12/2026, 05:53:31*