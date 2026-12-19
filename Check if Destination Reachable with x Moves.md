## 01. Check if Destination Reachable with x Moves

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/final-destination4628/1?source=explore)

### Problem Description

**Task:** Given three integers a, b, and x, where (a, b) represents a target position on an infinite 2D plane and x represents the exact number of moves available.
A robot starts at (0, 0) and in one move can travel one unit left, right, up, or down.
Find whether the robot can reach the position (a, b) in exactly x moves. Return true if possible; otherwise, return false.

#### Examples

##### Example 1

- **Input:**
```text
a = 5, b = 5, x = 11
```
- **Output:**
```text
false
```
- **Explanation:** The minimum number of moves required to reach (5, 5) is |5| + |5| = 10. One extra move remains, which is odd, so the robot cannot reach the destination in exactly 11 moves.

##### Example 2

- **Input:**
```text
a = 0, b = 0, x = 2
```
- **Output:**
```text
true
```
- **Explanation:** The robot can move one step away from the origin and return in the next step. Therefore, it can be at (0, 0) after exactly 2 moves.

#### Constraints

- **1.** `-10⁸ <= a,b <= 10⁸`
- **2.** `1 <= x <= 2*10⁸`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-19 23:02:28
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def canReach(self, a, b, x):
        d = abs(a) + abs(b)
        return x >= d and (x - d) % 2 == 0
```

*Generated on: 19/12/2026, 23:05:03*