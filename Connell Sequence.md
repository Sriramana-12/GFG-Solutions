## 01. Connell Sequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/connell-sequence0728/1?source=explore)

### Problem Description

**Task:** Given an integer n, generate the first n terms of the Connell Sequence. The sequence is formed in groups. First group contains the first 1 odd number.Second group contains the next 2 even numbers. Third group contains the next (after the above even) 3 odd numbers Fourth group contains the next 4 (after the above odd) even numbers, and so on. Return the first n terms of the sequence.Examples:Input: n = 6

#### Examples

##### Example 1

- **Output:**
```text
[1, 2]
```
- **Explanation:** The sequence consists of first odd number then one even number.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 11:42:25
- **Status:** Correct
- **Marks:** 2

```python
from math import isqrt

class Solution:
    def connellSequence(self, n):
        return [2 * i - (1 + isqrt(8 * i - 7)) // 2 for i in range(1, n + 1)]
```

*Generated on: 01/01/2027, 11:43:08*