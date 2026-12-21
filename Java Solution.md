## 01. Java Solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/divisible-numbers1521/1?source=explore)

### Problem Description

**Task:** Given two integers x and y. Find the smallest number that is greater than x and divisible by y.Examples:Input: x = 5, y = 3

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** 6 is the smallest number greater than 5 which is divisible by 3.

##### Example 2

- **Input:**
```text
x = 25, y = 13
```
- **Output:**
```text
26
```
- **Explanation:** 26 is the smallest number greater than 25 which is divisible by 13.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 06:19:15
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nextDivisible(self, x, y):
        # Code here
        return (x//y+1)*y
```

*Generated on: 21/12/2026, 06:20:28*