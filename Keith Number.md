## 01. Keith Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/keith-number2745/1?source=explore)

### Problem Description

**Task:** Given an integer n, find if it is a Keith Number. A number with k digits is called a Keith Number if it appears in a special sequence generated as follows:
The first k terms of the sequence are the digits of the number.
Every subsequent term is the sum of the previous k terms.
If the number itself appears in this sequence, it is a Keith Number.

#### Examples

##### Example 1

- **Input:**
```text
n = 197
```
- **Output:**
```text
true
```
- **Explanation:** 197 has 3 digits. The sequence starts with: 1, 9, 7 Next terms are: 17, 33, 57, 107, 197, ... Since 197 appears in the sequence, it is a Keith Number.

##### Example 2

- **Input:**
```text
n = 12
```
- **Output:**
```text
false
```
- **Explanation:** The sequence starts with: 1, 2 Next terms are: 3, 5, 8, 13, 21, ... 12 does not appear in the sequence.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n  *  k)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 11:41:22
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isKeith(self, n):
        seq = [int(c) for c in str(n)]
        d = len(seq)
        s = sum(seq)
        while s < n:
            seq.append(s)
            s = 2 * s - seq[-d - 1]
        return s == n
```

*Generated on: 01/01/2027, 11:41:57*