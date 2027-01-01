## 01. Nearest Power

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nearest-power0840/1?source=explore)

### Problem Description

**Task:** Given two integers n and m, find an integer which is a power of m and is nearest to n. If two powers of m are equally near to n, return the greater one.Examples:Input: n = 6, m = 3

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** Both 2 (2¹) and 4 (2²) are equally near to 3. Since 4 is greater, the output is 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(max(log n, log m))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 11:45:05
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def nearestPower(self, n, m):
        if m == 1:
            return 1
        power = 1
        while power < n:
            power *= m
        high = power
        low = high // m
        if low == 0:
            return high
        if n - low < high - n:
            return low
        return high
```

#### Solution 2 (Python)

- **Submitted:** 2027-01-01 11:43:40
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nearestPower(self, n, m):
        if m == 1:
            return 1
        power = 1
        while power < n:
            power *= m
        high = power
        low = high // m
        if low == 0:
            return high
        if n - low < high - n:
            return low
        return high
```

*Generated on: 01/01/2027, 11:46:38*