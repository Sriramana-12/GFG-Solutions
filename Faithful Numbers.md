## 01. Faithful Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/faithful-numbers0014/1?source=explore)

### Problem Description

**Task:** Given an integer n, find the n-th faithful number. A faithful number is a positive integer that can be represented as the sum of distinct powers of 7, where each power of 7 may be used at most once.
In other words, every faithful number has the form: 7^a_1 + 7^a_2 + ... + 7^a_k
Where a_1 , a_2 , ..., a_k are distinct non-negative integers.

#### Examples

##### Example 1

- **Input:**
```text
n = 3
```
- **Output:**
```text
8
```
- **Explanation:** The first three faithful numbers are 1, 7, and 8. Hence, the 3rd faithful number is 8.

##### Example 2

- **Input:**
```text
n = 7
```
- **Output:**
```text
57
```
- **Explanation:** The first seven faithful numbers are 1, 7, 8, 49, 50, 56, 57. Hence, the 7th faithful number is 57.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-28 21:00:10
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nthFaithfulNum(self, n: int) -> int:
        result = 0
        power = 1
        while n:
            if n & 1:
                result += power
            power *= 7
            n >>= 1
        return result
```

*Generated on: 28/12/2026, 21:00:35*