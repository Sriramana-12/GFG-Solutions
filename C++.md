## 01. C++

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/tom-and-jerry1325/1?source=explore)

### Problem Description

**Task:** Given an integer n, Tom and Jerry play a game. On each turn, a player chooses a divisor of the current value of n that is less than n and subtracts it from n. The resulting value becomes the n for the next turn. A player who has no valid divisor to subtract loses the game. Tom makes the first move, and both players play optimally. Return true if Tom wins; otherwise, return false.Note: When n = 1, there is no divisor less than n, so the player whose turn it is, loses.Examples:Input: n = 2

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** Tom can only subtract 1 from 3, making n = 2. Jerry then subtracts 1 from 2, making n = 1. Tom has no valid move, so Tom loses.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-14 10:03:07
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def numsGame(self, n: int) -> bool:
        # code here 
        return n%2==0
```

*Generated on: 14/12/2026, 10:03:46*