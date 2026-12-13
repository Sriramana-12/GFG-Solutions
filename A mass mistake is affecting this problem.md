## 01. A mass mistake is affecting this problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/magical-box5306/1?source=explore)

### Problem Description

**Task:** Given two integers p and a, where,
p represents the perimeter
a represents the surface area of a cuboid,
Find the maximum possible volume of the cuboid and return it rounded to 2 decimal places.

> **Note:** It is guaranteed that a valid cuboid always exists for the given values.

#### Examples

##### Example 1

- **Input:**
```text
p = 22, a = 15
```
- **Output:**
```text
3.02
```
- **Explanation:** The maximum attainable volume of the cuboid is 3.02

##### Example 2

- **Input:**
```text
p = 20, a = 5Output: 0.33
```
- **Explanation:** The maximum attainable volume of the cuboid is 0.33

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 10:06:17
- **Status:** Correct
- **Marks:** 2

```python
import math

class Solution:
    def maxVolume(self, p: int, a: int) -> float:
        length = (p - math.sqrt(p * p - 24 * a)) / 12
        volume = length * (a / 2 - length * (p / 4 - length))
        return round(volume, 2)
```

*Generated on: 13/12/2026, 10:06:50*