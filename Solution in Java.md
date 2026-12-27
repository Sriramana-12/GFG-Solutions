## 01. Solution in Java

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/numbers-with-same-first-and-last-digit4228/1?source=explore)

### Problem Description

**Task:** Given a range of numbers starting with integer L and ending at R, count the numbers which have same first and last digits.

#### Examples

##### Example 1

- **Input:**
```text
l = 7, r = 68
```
- **Output:**
```text
9
```
- **Explanation:** Range numbers with the same first and last digits are[7, 8, 9, 11, 22, 33, 44 ,55, 66].

##### Example 2

- **Input:**
```text
l = 5, r = 40
```
- **Output:**
```text
8
```
- **Explanation:** Range Numbers with the same first and last digits are[5, 6, 7, 8, 9, 11, 22, 33, 44].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-27 05:48:01
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def numbersInRange(self, l: int, r: int) -> int:
        if l > r:
            return 0

        def f(N):
            if N <= 0:
                return 0
            cnt = min(N, 9)
            for L in range(2, 10):
                p = 10 ** (L - 1)
                if p > N:
                    break
                for d in range(1, 10):
                    base = d * p + d
                    if N < base:
                        break
                    cnt += min(10 ** (L - 2), (N - base) // 10 + 1)
            return cnt

        return f(r) - f(l - 1)
```

*Generated on: 27/12/2026, 05:48:35*