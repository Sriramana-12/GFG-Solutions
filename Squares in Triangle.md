## 01. Squares in Triangle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-number-of-22-squares/1?source=explore)

### Problem Description

**Task:** Given the base (in units) of a right-angled isoceles traingle, find the maximum number of 2X2 squares that can fit in the triangle with given base.

#### Examples

##### Example 1

- **Input:**
```text
base = 8
```
- **Output:**
```text
6 The bottom row can accommodate 3 squares, the next row 2 squares, and the top row 1 square. Hence, the maximum number of 2 × 2 squares that can fit inside the triangle is: 3 + 2 + 1 = 6.
```

##### Example 2

- **Input:**
```text
base = 7
```
- **Output:**
```text
3
```
- **Explanation:** In the base we can keep 2 squares and above the two squares we can only keep 1 square. So the total number of squares are equal to 3.

#### Constraints

- **1.** `1 ≤ base ≤ 92682`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-18 06:14:52
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def numberOfSquares(self, base):
        k = base // 2
        return k * (k - 1) // 2
```

*Generated on: 18/12/2026, 06:15:24*