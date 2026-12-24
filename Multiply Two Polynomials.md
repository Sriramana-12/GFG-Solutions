## 01. Multiply Two Polynomials

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/multiply-two-polynomals0721/1?source=explore)

### Problem Description

**Task:** Given two arrays a[] and b[] representing two polynomials, where the element at index i denotes the coefficient of x^i. Your task is to multiply the two polynomials and return an array containing the coefficients of the resultant polynomial.Note: The coefficients are stored in increasing order of their exponents, starting from x^0. If the sizes of the two arrays are n and m, the resultant array will contain n + m - 1 elements.Examples:Input: a[] = [5, 0, 10, 6], b[] = [1, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[4, 36, 14, 39, 79, 23, 34, 35]Explanation: First polynomial: 1 + 9x^1 + 3x^2 + 4x^3 + 7x^4Second polynomial: 4 + 0x^1 + 2x^2 + 5x^3Product polynomial: 4 + 36x^1 + 14x^2 + 39x^3 + 79x^4 + 23x^5 + 34x^6 + 35x^7
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-24 20:46:35
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def multiply(self, a: list[int], b: list[int]) -> list[int]:
        m, n = len(a), len(b)
        prod = [0] * (m + n - 1)
        for i in range(m):
            for j in range(n):
                prod[i + j] += a[i] * b[j]
        return prod
```

*Generated on: 24/12/2026, 20:47:15*