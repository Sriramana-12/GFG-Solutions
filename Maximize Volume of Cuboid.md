## 01. Maximize Volume of Cuboid

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximize-the-volume-of-cuboid5632/1?source=explore)

### Problem Description

**Task:** Given an integer n representing the sum of the length, breadth, and height of a cuboid, find the maximum possible volume of the cuboid such that the sum of its three sides equals n.

#### Examples

##### Example 1

- **Input:**
```text
n = 8
```
- **Output:**
```text
18
```
- **Explanation:** Among all possible edge triplets summing to 8, [2, 3, 3] gives the maximum volume = 2 * 3 * 3 = 18.

##### Example 2

- **Input:**
```text
n = 6
```
- **Output:**
```text
8
```
- **Explanation:** Among all possible edge triplets summing to 6, [2, 2, 2] gives the maximum volume = 2 * 2 * 2 = 8.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 06:36:39
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def maximizeVolume(self, n):
        a, r = divmod(n, 3)
        if r == 0:
            return a * a * a
        if r == 1:
            return a * a * (a + 1)
        return a * (a + 1) * (a + 1)
```

*Generated on: 31/12/2026, 06:37:02*