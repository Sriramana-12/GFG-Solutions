## 01. Students with Max Average

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/student-record1752/1?source=explore)

### Problem Description

**Task:** Given a string array names[] containing the names of n students and a 2D integer array marks[][], where marks[i] contains the marks of the i-th student in three subjects, find the student or students having the maximum average score.The i-th element of names corresponds to the i-th row of marks.The division is performed using integer division, so the average is rounded down.If multiple students have the same maximum average, include all their names in the same order as they appear in names.Return a string containing the names of all students with the maximum average, followed by the maximum average.Examples:Input: names[] = ["Shrikanth", "Ram"], marks[][] = [[20, 30, 10], [100, 50, 10]]

#### Examples

##### Example 1

- **Output:**
```text
Rocky Suresh 66
```
- **Explanation:** Rocky has an average of (100 + 90 + 10) / 3 = 66, and Suresh has an average of (10 + 90 + 100) / 3 = 66. Both have the maximum average, so their names are returned in the same order as they appear in names[].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 05:35:09
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def studentRecord(self, names, marks):
        best = -1
        res = []
        for name, m in zip(names, marks):
            avg = sum(m) // 3
            if avg > best:
                best = avg
                res = [name]
            elif avg == best:
                res.append(name)
        return " ".join(res) + " " + str(best)
```

*Generated on: 29/12/2026, 05:35:40*