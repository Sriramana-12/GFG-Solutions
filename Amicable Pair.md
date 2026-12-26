## 01. Amicable Pair

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/amicable-pair0804/1?source=explore)

### Problem Description

**Task:** Given two integers a and b, find if they form an amicable pair.Two distinct numbers are called amicable numbers if:The sum of all proper divisors of a is equal to b, andThe sum of all proper divisors of b is equal to a.A proper divisor of a number is a positive divisor other than the number itself.Examples:Input: a = 220 , b = 284

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The sum of the proper divisors of 10 is 1 + 2 + 5 = 8, which is not equal to 20. Therefore, 10 and 20 do not form an amicable pair.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(a) + sqrt(b))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 05:49:26
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isAmicable(self, a, b):
        def proper_sum(n):
            if n < 2:
                return 0
            s = 1
            i = 2
            while i * i <= n:
                if n % i == 0:
                    s += i
                    if i != n // i:
                        s += n // i
                i += 1
            return s

        return proper_sum(a) == b and proper_sum(b) == a
```

*Generated on: 26/12/2026, 05:49:53*