## 01. Arithmetic Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/arithmetic-number2815/1)

### Problem Description

**Task:** Given three integers a, b, and c, where a is the first term and c is the common difference of an arithmetic sequence, find whether b exists in the sequence or not.Examples:Input: a = 1, b = 3, c = 2

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 2 is not present in the sequence.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-03 14:24:28
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def inSequence(self, a: int, b: int, c: int) -> bool:
        if a == b:
            return True

        if c == 0:
            return False

        diff = b - a

        # b must be ahead of a and reachable by repeated addition of c
        if diff > 0 and diff % c == 0:
            return True

        return False
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-03 14:18:52
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def inSequence(self, a: int, b: int, c: int) -> bool:
        if a == b:
            return True

        if c == 0:
            return False

        diff = b - a

        # b must be ahead of a and reachable by repeated addition of c
        if diff > 0 and diff % c == 0:
            return True

        return False
```

*Generated on: 03/12/2026, 14:24:45*