## 01. Pairs with Given GCD and LCM

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/possible-pairs1550/1?source=explore)

### Problem Description

**Task:** Given two integers x and y representing the GCD and LCM of two unknown positive integers a and b, count the number of valid pairs (a, b) satisfying these conditions. Note that (a, b) and (b, a) are counted as distinct pairs when a ≠ b.

#### Examples

##### Example 1

- **Input:**
```text
x = 2, y = 12
```
- **Output:**
```text
4
```
- **Explanation:** The valid pairs are (2, 12), (4, 6), (6, 4), and (12, 2), since each pair has GCD = 2 and LCM = 12.

##### Example 2

- **Input:**
```text
x = 6, y = 4
```
- **Output:**
```text
0
```
- **Explanation:** LCM must always be a multiple of GCD. Since y is not divisible by x, no valid pair exists.

#### Constraints

- **1.** `1 ≤ x, y ≤ 10⁴`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n)log(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:31:41
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def pairCount(self, x, y):
        if y % x != 0:
            return 0
        m = y // x
        w = 0
        p = 2
        while p * p <= m:
            if m % p == 0:
                w += 1
                while m % p == 0:
                    m //= p
            p += 1
        if m > 1:
            w += 1
        return 1 << w
```

*Generated on: 26/12/2026, 05:32:10*