## 01. Right Angled Triangle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/right-angled-triangles4729/1?source=explore)

### Problem Description

**Task:** Given three integers a, b, and c, find if they can be the side lengths of a right-angled triangle. Examples:Input: a = 3, b = 4, c = 5

#### Examples

##### Example 1

- **Output:**
```text
falseExplanation: The given sides cannot form a right-angled triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 06:15:35
- **Status:** Correct
- **Marks:** 2

```python
class Solution:

    def rightAngTri(self, a, b, c):
        """ code here """
        x,y,z=sorted((a,b,c))
        return x>0 and x*x+y*y==z*z
```

*Generated on: 21/12/2026, 06:16:05*