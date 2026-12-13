## 01. LCM of Two Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lcm-of-two-numbers/1?source=explore)

### Problem Description

**Task:** Given two positive integers a and b, find the Least Common Multiple (LCM) of the two numbers.Examples:Input: a = 12, b = 18Output: 36Explanation: LCM of 12 and 18 is 36Input: a = 5, b = 11Output: 55Explanation: LCM of 5 and 11 is 55

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(a,b))
- **Expected Auxiliary Space Complexity:** O(log(min(a,b))

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 09:50:13
- **Status:** Correct
- **Marks:** 2

```python
import math
class Solution:
       
    def lcm(self, a, b):
        # code here
        return abs(a*b)//math.gcd(a,b)
```

*Generated on: 13/12/2026, 09:50:42*