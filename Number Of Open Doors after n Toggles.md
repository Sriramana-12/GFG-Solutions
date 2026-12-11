## 01. Number Of Open Doors after n Toggles

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-open-doors1552/1?source=explore)

### Problem Description

**Task:** Consider a long alley with a n number of doors on one side.
All the doors are closed initially.
You move to and fro in the alley changing the states of the doors as follows.
In the first go, you toggle the states of doors numbered 1, 2, 3, , n.
In the second go, you toggle the states of doors numbered 2, 4, 6
In the third go, you alter the states of doors numbered 3, 6, 9
You continue this till the nth go in which you alter the state of the door numbered n.
You need to find the number of open doors at the end of the procedure.

#### Examples

##### Example 1

- **Input:**
```text
n = 2
```
- **Output:**
```text
1
```
- **Explanation:** Following the sequence 4 times, we can see that only 1st door will remain open.

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
2
```
- **Explanation:** Following the sequence 4 times, we can see that only 1st and 4th doors will remain open.

#### Constraints

- **1.** `1 <= n <= 10⁹`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-11 14:06:39
- **Status:** Correct
- **Marks:** 2

```python
import math

class Solution:
    def noOfOpenDoors(self, n):
        return math.isqrt(n)
```

*Generated on: 11/12/2026, 14:07:23*