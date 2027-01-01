## 01. Divisible by 13

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/divisible-by-13/1?source=explore)

### Problem Description

**Task:** Given a number represented as a string s (which may be very large), check whether it is divisible by 13 or not.

#### Examples

##### Example 1

- **Input:**
```text
s = "2911285"Output : trueExplanation: 2911285 / 13 = 223945, which is a whole number with no remainder.
```

##### Example 2

- **Input:**
```text
s = "27"Output : falseExplanation: 27 / 13 ≈ 2.0769..., which is not a whole number (there is a remainder).
```

#### Constraints

- **1.** `1 ≤ s.size() ≤ 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 16:01:13
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def divby13(self, s):
        r = 0
        for ch in str(s):
            r = (r * 10 + int(ch)) % 13
        return r == 0
```

*Generated on: 01/01/2027, 16:01:51*