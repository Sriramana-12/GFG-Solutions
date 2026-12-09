## 01. Mean And Median of Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/mean-and-median-1587115620/1?source=explore)

### Problem Description

**Task:** Given an array of positive integer arr[]. Find the mean and median of the array. Where mean is the average value of the given array, median is the average of the two middle elements.Note: Return the floor value of mean and median.Examples:Input: arr[] = [1, 2, 19, 28, 5]

#### Examples

##### Example 1

- **Output:**
```text
4 3
```
- **Explanation:** mean is floor ((2 + 8 + 3 + 4)/4) = 4.median is floor ((3 + 4)/2) = 3

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-09 14:15:34
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def median(self, arr):
        arr.sort()
        n=len(arr)
        
        if n %2==1:
            return arr[n//2]
        else:
            return (arr[n // 2] + arr[n // 2 - 1]) // 2
    def mean(self, arr):
        return (sum(arr)//len(arr))
```

*Generated on: 09/12/2026, 14:16:07*