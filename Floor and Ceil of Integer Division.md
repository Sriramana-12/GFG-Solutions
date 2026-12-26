## 01. Floor and Ceil of Integer Division

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/floor-and-ceil-of-integer-division/1?source=explore)

### Problem Description

**Task:** You are given two integers a and b (where b ≠ 0). The task is to compute both the floor division and ceiling division of the expression a / b.The floor of the division a / b , denoted as ⌊ a / b ⌋ is the greatest integer less than or equal to a / b.The ceil of the division a / b, denoted as ⌈ a / b ⌉ is the smallest integer greater than or equal to a / b.Examples:Input: a = 5, b = 3Output: [1, 2]Explanation: 5 / 3 is 1.666.. , so floor is 1 and ceil is 2.Input: a = -7, b = 2Output: [-4, -3]Explanation: -7 / 2 is -3.5 , so floor is -4 and ceil is -3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:34:33
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def divFloorCeil(self, a, b):
        # code here
        floor=a//b
        ceil=-((-a)//b)
        return[floor,ceil]
```

*Generated on: 26/12/2026, 05:35:07*