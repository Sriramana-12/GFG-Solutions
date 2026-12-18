## 01. Day of the Week

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/day-of-the-week1637/1?source=explore)

### Problem Description

**Task:** Given an array date[] = [d, m, y], where d denotes the day, m denotes the month, and y denotes the year, Write a program that calculates the day of the week for any particular date in the past or future.

#### Examples

##### Example 1

- **Input:**
```text
date[] = [28, 12, 1995]
```
- **Output:**
```text
Thursday
```
- **Explanation:** 28 December 1995 was a Thursday.

##### Example 2

- **Input:**
```text
date[] = [30, 8, 2010]
```
- **Output:**
```text
Monday
```
- **Explanation:** 30 August 2010 was a Monday.

#### Constraints

- **1.** `1 ≤ d ≤ 311 ≤ m ≤ 121 ≤ y ≤ 2100`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-18 06:37:33
- **Status:** Correct
- **Marks:** 2

```python
from datetime import date as dt

class Solution:
    def getDayOfWeek(self, date: list[int]) -> str:
        d, m, y = date
        days = ["Monday", "Tuesday", "Wednesday", "Thursday",
                "Friday", "Saturday", "Sunday"]
        return days[dt(y, m, d).weekday()]
```

*Generated on: 18/12/2026, 06:43:28*