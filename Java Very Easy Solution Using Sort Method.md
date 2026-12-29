## 01. Java Very Easy Solution Using Sort Method

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-number-by-rearranging-digits-of-a-given-number0820/1?source=explore)

### Problem Description

**Task:** Given a numeric string s, rearrange its digits to form the smallest possible number. The result must not contain leading zeros.Examples:Input: s = "846903"

#### Examples

##### Example 1

- **Output:**
```text
"304689"
```
- **Explanation:** 304689 is the smallest number by rearranging the digits.

##### Example 2

- **Input:**
```text
s = "55010"
```
- **Output:**
```text
"10055"
```
- **Explanation:** 10055 is the smallest number by rearranging the digts.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 05:48:43
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public String minimumNumber(String s) {
        // code here
        char[] arr=s.toCharArray();
        Arrays.sort(arr);
        int i=0;
        int n=arr.length;
        while(i<n&&arr[i]=='0')i++;
        if(i<n){
            char temp=arr[i];
            arr[i]=arr[0];
            arr[0]=temp;
        }
        return new String(arr);
    }
}
```

*Generated on: 29/12/2026, 05:49:09*