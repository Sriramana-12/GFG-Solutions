## 01. Hour and Minute Hands Angle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/angle-between-hour-and-minute-hand0545/1?source=explore)

### Problem Description

**Task:** Given a string s representing time in 24-hour format "HH:MM", compute the smallest angle in degrees between the hour and minute hands of an analog clock. Examples:Input: s = "06:00"

#### Examples

##### Example 1

- **Output:**
```text
7.500
```
- **Explanation:** When the time is 03:15, the angle between the hour and minute hands of the clock is 7.500 degrees.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-02 19:31:42
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def getAngle(self, s: str) -> float:
        h = int(s[0:2]) % 12
        m = int(s[3:5])
        hour_angle = 0.5 * (h * 60 + m)
        minute_angle = 6 * m
        angle = abs(hour_angle - minute_angle)
        return min(angle, 360 - angle)
```

*Generated on: 02/01/2027, 19:32:14*