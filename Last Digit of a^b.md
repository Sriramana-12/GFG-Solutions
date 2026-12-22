## 01. Last Digit of a^b

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-last-digit-of-ab-for-large-numbers1936/1?source=explore)

### Problem Description

**Task:** Given two integers a and b in the form of strings. Return the last digit of a^b.Examples:Input: a = "3", b = "10"

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** 6² = 36. Last digit is 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|b|)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 05:38:09
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def getLastDigit(self, a, b):
        # code here
        return (pow(int(a),int(b),10))
```

*Generated on: 22/12/2026, 05:38:54*