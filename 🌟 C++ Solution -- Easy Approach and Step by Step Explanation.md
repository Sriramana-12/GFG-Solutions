## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 15:39:25
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def isCyclic(self, adj: list[list[int]]) -> bool:
        V = len(adj)
        visited = [False] * V
        inStack = [False] * V

        def dfs(node):
            visited[node] = True
            inStack[node] = True

            for neighbor in adj[node]:
                if not visited[neighbor]:
                    if dfs(neighbor):
                        return True
                elif inStack[neighbor]:
                    return True

            inStack[node] = False
            return False

        for i in range(V):
            if not visited[i]:
                if dfs(i):
                    return True

        return False
```

*Generated on: 04/12/2026, 15:40:00*