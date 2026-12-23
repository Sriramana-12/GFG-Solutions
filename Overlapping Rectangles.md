## 01. Overlapping Rectangles

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/overlapping-rectangles1924/1?source=explore)

### Problem Description

**Task:** Given two rectangles, find if the given two rectangles overlap or not. A rectangle is denoted by providing the x and y coordinates of two points: the left top corner and the right bottom corner of the rectangle. Two rectangles sharing a side are considered overlapping. (l1[] and r1[] are the extreme points of the first rectangle and l2[] and r2[] are the extreme points of the second rectangle).Note: It may be assumed that all sides of rectangles are parallel to the coordinate axis (2 sides parallel to X axis and other sides to Y axis).Examples:Input: l1[] = [0, 10], r1[] = [10, 0], l2[] = [5, 5], r2[] = [15, 0]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The rectangles do not overlap.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 20:47:29
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public boolean doOverlap(int l1[], int r1[], int l2[], int r2[]) {
        
        if (l1[0] > r2[0] || l2[0] > r1[0]) return false;

       
        if (l1[1] < r2[1] || l2[1] < r1[1]) return false;

        return true;
    }
};
```

*Generated on: 23/12/2026, 20:47:58*