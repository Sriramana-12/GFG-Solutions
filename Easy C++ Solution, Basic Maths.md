## 01. Easy C++ Solution, Basic Maths

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/even-fibonacci-numbers-sum1455/1?source=explore)

### Problem Description

**Task:** Given a number n find the sum of all the even valued terms in the Fibonacci sequence less than or equal to n.The first few terms of Fibonacci Numbers are, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233 ,… (Even numbers are highlighted).

#### Examples

##### Example 1

- **Input:**
```text
n = 8
```
- **Output:**
```text
10
```
- **Explanation:** There are two even fibonacci numbers less than equal to 8, 8 and 2 so sum is 8 + 2 = 10.

##### Example 2

- **Input:**
```text
n = 89
```
- **Output:**
```text
44
```
- **Explanation:** There are three even fibonacci numbers less than equal to 89, 8, 2 and 34 so sum is 8 + 2 + 34 = 44.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁹`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:21:57
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def evenFibSum(self, n: int) -> int:
        a, b = 0, 2
        total = 0
        while b <= n:
            total += b
            a, b = b, 4 * b + a
        return total
```

*Generated on: 26/12/2026, 05:22:32*