## 01. Ways to Color Balls

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ball-coloring3450/1?source=explore)

### Problem Description

**Task:** Given n balls arranged in a line, each ball must be colored either RED or BLUE. A coloring is considered valid if the number of adjacent positions where the color changes (from RED to BLUE or BLUE to RED) is at most 2. Find the total number of valid ways to color all the balls.

#### Examples

##### Example 1

- **Input:**
```text
n = 1
```
- **Output:**
```text
2
```
- **Explanation:** Possible ways to color are {{R}, {B}}. So the answer is 2 .

##### Example 2

- **Input:**
```text
n = 2
```
- **Output:**
```text
4
```
- **Explanation:** Possible ways to color are {{RB},{BR},{RR},{BB}}. So the answer is 4.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁴`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 21:10:38
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def noOfWays(self, n: int) -> int:
        # code here
        return n*(n-1)+2
```

*Generated on: 23/12/2026, 21:11:03*