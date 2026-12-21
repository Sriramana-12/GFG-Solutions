## 01. Area of a Circle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/area-of-a-circle/1?source=explore)

### Problem Description

**Task:** Given the radius of circle r. The task is to find the area of circle.Examples:Input: r = 5Output: 78.53982Explanation: As area = π * r * r = π * 5 * 5 = 78.53982Input: r = 2Output: 12.56637Explanation: As area = π * r * r = π * 2 * 2 = 12.56637

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 06:00:50
- **Status:** Correct
- **Marks:** 2

```python
import math
class Solution:
    def calculateArea(self, r: float) -> float:
        
        #code here
        return math.pi*r*r
```

*Generated on: 21/12/2026, 06:01:21*