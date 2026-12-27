## 01. Addition Carry Counter

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/carry-counter0937/1?source=explore)

### Problem Description

**Task:** Given two non-negative integers s1 and s2 as strings, count the number of carry operations that occur while adding them digit by digit.Return the total number of carries generated during the addition of s1 and s2.Examples:Input: s1 = "34", s2 = "25"

#### Examples

##### Example 1

- **Output:**
```text
2 There are 2 carries when s1 and s2 are added.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|N|)
- **Expected Auxiliary Space Complexity:** O(|N|)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-27 05:54:51
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def getCarries(self, s1, s2):
        i, j = len(s1) - 1, len(s2) - 1
        carry = 0
        count = 0
        while i >= 0 or j >= 0:
            d1 = int(s1[i]) if i >= 0 else 0
            d2 = int(s2[j]) if j >= 0 else 0
            total = d1 + d2 + carry
            if total >= 10:
                carry = 1
                count += 1
            else:
                carry = 0
            i -= 1
            j -= 1
        return count
```

*Generated on: 27/12/2026, 05:55:16*