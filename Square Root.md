## 01. Square Root

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/square-root/1)

### Problem Description

**Task:** Given a positive integer n, find the square root of n. If n is not a perfect square, then return the floor value.Floor value of any number is the greatest Integer which is less than or equal to that number.Examples: Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: 1 is a perfect square, so its square root is 1.
```
- **Explanation:** Since, 11 is not a perfect square, floor of square root of 11 is 3.Input: n = 1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 15:12:53
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def floorSqrt(self, n): 
        # code here
        return int (n ** 0.5)
```

*Generated on: 04/12/2026, 15:13:24*