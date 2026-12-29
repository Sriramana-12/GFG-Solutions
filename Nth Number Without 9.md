## 01. Nth Number Without 9

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-natural-number/1?source=explore)

### Problem Description

**Task:** Given a positive integer n as string. Find n^th natural number after removing all the numbers containing the digit 9 and return it as string.Examples:Input: n = "8"

#### Examples

##### Example 1

- **Output:**
```text
"10"
```
- **Explanation:** After removing natural numbers which contains digit 9, first 9 numbers are 1,2,3,4,5,6,7,8,10 and 9^th number is 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 05:51:36
- **Status:** Correct
- **Marks:** 4

```java
import java.math.BigInteger;

class Solution {
    public String findNth(String n) {
        return new BigInteger(n).toString(9);
    }
}
```

*Generated on: 29/12/2026, 05:51:59*