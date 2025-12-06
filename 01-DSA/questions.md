# 01-DSA — Questions & Answers

## 1. First non-repeating character in a string

**Answer:**
Use frequency map and second pass to find first unique; handle unicode with HashMap.

**Sample code:**
```java
public static int firstUniqueChar(String s){ int[] f=new int[256]; for(char c: s.toCharArray()) f[c]++; for(int i=0;i<s.length();i++) if(f[s.charAt(i)]==1) return i; return -1; }
```

**Complexity:** O(n) time, O(1) space for ASCII

**Follow-up / Discussion:**
How to handle streaming input? Use queue + map.

---

## 2. Reverse linked list (iterative)

**Answer:**
Iteratively reverse pointers using prev/curr, in-place.

**Sample code:**
```java
ListNode prev=null, cur=head; while(cur!=null){ ListNode nxt=cur.next; cur.next=prev; prev=cur; cur=nxt;} return prev;
```

**Complexity:** O(n) time, O(1) space

**Follow-up / Discussion:**
Reverse sublist between m and n.

---

## 3. Detect cycle in linked list (Floyd)

**Answer:**
Use slow and fast pointers; to find entry reset one pointer to head and move both.

**Sample code:**
```java
public boolean hasCycle(ListNode h){ ListNode s=h,f=h; while(f!=null&&f.next!=null){s=s.next; f=f.next.next; if(s==f) return true;} return false; }
```

**Complexity:** O(n) time, O(1) space

**Follow-up / Discussion:**
Find cycle length after detection.

---

## 4. Two-sum indices

**Answer:**
HashMap single-pass storing value->index and checking complement.

**Sample code:**
```java
Map<Integer,Integer> m=new HashMap<>(); for(int i=0;i<a.length;i++){int c=target-a[i]; if(m.containsKey(c)) return new int[]{m.get(c),i}; m.put(a[i],i);} 
```

**Complexity:** O(n) time, O(n) space

**Follow-up / Discussion:**
If array sorted, two-pointer approach.

---

## 5. Longest substring without repeating chars

**Answer:**
Sliding window with last-index map, move left boundary on repeats.

**Sample code:**
```java
int[] last=new int[256]; Arrays.fill(last,-1); int start=0, max=0; for(int i=0;i<s.length();i++){ start=Math.max(start,last[s.charAt(i)]+1); max=Math.max(max,i-start+1); last[s.charAt(i)]=i; }
```

**Complexity:** O(n) time, O(1) space

**Follow-up / Discussion:**
Generalize to at most k distinct characters.

---

## 6. Merge k sorted lists

**Answer:**
Min-heap of size k storing current heads, pop & push next; O(N log k).

**Sample code:**
```java
PriorityQueue<ListNode> pq = new PriorityQueue<>((a,b)->a.val-b.val);
```

**Complexity:** O(N log k)

**Follow-up / Discussion:**
Alternative: divide and conquer merging.

---

## 7. Binary tree inorder iterative

**Answer:**
Use stack to traverse left spine, pop and visit, then go right.

**Sample code:**
```java
Stack<TreeNode> st=new Stack<>(); TreeNode cur=root; while(cur!=null||!st.isEmpty()){ while(cur!=null){st.push(cur); cur=cur.left;} cur=st.pop(); visit(cur); cur=cur.right; }
```

**Complexity:** O(n) time, O(h) space

**Follow-up / Discussion:**
Morris traversal for O(1) space.

---

## 8. Lowest Common Ancestor (binary tree)

**Answer:**
Recursive solution returning node if found in left and right subtrees.

**Sample code:**
```java
TreeNode lca(TreeNode r, TreeNode p, TreeNode q){ if(r==null) return null; if(r==p||r==q) return r; TreeNode L=lca(r.left,p,q); TreeNode R=lca(r.right,p,q); if(L!=null&&R!=null) return r; return L!=null?L:R; }
```

**Complexity:** O(n) time, O(h) space

**Follow-up / Discussion:**
LCA in BST optimized using ordering.

---

## 9. Number of islands

**Answer:**
DFS/BFS to mark visited lands and count islands.

**Sample code:**
```java
for each cell if(grid[i][j]=='1'){count++; dfs(i,j);} 
```

**Complexity:** O(mn) time

**Follow-up / Discussion:**
Union-Find alternative.

---

## 10. Trapping Rain Water

**Answer:**
Two-pointer maintaining leftMax and rightMax, accumulate min(leftMax,rightMax)-height.

**Sample code:**
```java
int l=0,r=n-1,leftMax=0,rightMax=0; while(l<=r){ if(height[l]<height[r]){ if(height[l]>=leftMax) leftMax=height[l]; else res+=leftMax-height[l]; l++; } else { if(height[r]>=rightMax) rightMax=height[r]; else res+=rightMax-height[r]; r--; } }
```

**Complexity:** O(n) time, O(1) space

**Follow-up / Discussion:**
Stack method alternative.

---

## 11. Top K elements

**Answer:**
Min-heap of size k for streaming; QuickSelect for average O(n).

**Sample code:**
```java
PriorityQueue<Integer> pq=new PriorityQueue<>();
```

**Complexity:** O(n log k)

**Follow-up / Discussion:**
When k small use heap.

---

## 12. Sliding window maximum

**Answer:**
Deque to keep indices of potential maxima, amortized O(n).

**Sample code:**
```java
Deque<Integer> dq=new ArrayDeque<>();
```

**Complexity:** O(n) time

**Follow-up / Discussion:**
Explain amortized complexity.

---

## 13. Word Ladder (BFS)

**Answer:**
BFS on word graph using pattern neighbors or bidirectional BFS for optimization.

**Sample code:**
```java
BFS with queue + pattern map
```

**Complexity:** O(N * L^2) naive

**Follow-up / Discussion:**
Bidirectional BFS reduces search space.

---

## 14. Coin change (min coins) DP

**Answer:**
Unbounded knapsack DP initializing dp[0]=0 and computing min coins.

**Sample code:**
```java
int[] dp=new int[amount+1]; Arrays.fill(dp,amount+1); dp[0]=0; for(int c:coins) for(int a=c;a<=amount;a++) dp[a]=Math.min(dp[a], dp[a-c]+1);
```

**Complexity:** O(amount * coins)

**Follow-up / Discussion:**
Number of ways variant.

---

## 15. Binary search variants and 'search on answer'

**Answer:**
Templates for lower_bound/upper_bound and binary search on monotonic predicate.

**Sample code:**
```java
int l=..., r=...; while(l<=r){ int m=l+(r-l)/2; if(cond(m)) r=m-1; else l=m+1; }
```

**Complexity:** O(log n)

**Follow-up / Discussion:**
Apply to capacity/optimization problems.

---

## 16. Merge intervals

**Answer:**
Sort by start and merge overlapping intervals by extending end.

**Sample code:**
```java
sort intervals; iterate merging overlaps
```

**Complexity:** O(n log n)

**Follow-up / Discussion:**
Insert new interval variant.

---

## 17. Kth smallest in BST

**Answer:**
Inorder traversal until k-th element; augment nodes with subtree sizes for O(h).

**Sample code:**
```java
Iterative inorder with stack
```

**Complexity:** O(h) time with augmentation

**Follow-up / Discussion:**
Augment tree for fast select.

---

## 18. Implement LRU Cache

**Answer:**
Use LinkedHashMap accessOrder=true or HashMap + DoublyLinkedList for O(1) ops.

**Sample code:**
```java
Use LinkedHashMap with removeEldestEntry override
```

**Complexity:** O(1) average

**Follow-up / Discussion:**
Distributed LRU with consistent hashing.

---

## 19. LIS (n log n)

**Answer:**
Patience sorting tails array with binary search yields O(n log n).

**Sample code:**
```java
int[] tails=new int[n]; int size=0; for(int x:arr){ int i=Arrays.binarySearch(tails,0,size,x); if(i<0) i=-(i+1); tails[i]=x; if(i==size) size++; }
```

**Complexity:** O(n log n)

**Follow-up / Discussion:**
Reconstruct sequence.

---

## 20. Topological sort (Kahn's algorithm)

**Answer:**
Compute indegrees, enqueue zeros, pop and reduce neighbors.

**Sample code:**
```java
Use queue and indegree array
```

**Complexity:** O(V+E)

**Follow-up / Discussion:**
Detect cycles and multiple valid orders.

---

## 21. N-Queens backtracking

**Answer:**
Place queens row by row with column and diagonal pruning; bitmask optimization for speed.

**Sample code:**
```java
Backtracking with sets or bitmasks
```

**Complexity:** Exponential (practical for n<=14 with bitmask)

**Follow-up / Discussion:**
Count solutions variation.

---

## 22. Graph shortest paths (Dijkstra vs Bellman-Ford)

**Answer:**
Dijkstra for non-negative weights using PQ; Bellman-Ford for negative weights and cycle detection.

**Sample code:**
```java
Dijkstra with PQ; Bellman-Ford relaxation
```

**Complexity:** O(E log V) for Dijkstra with PQ

**Follow-up / Discussion:**
SPFA caveats and optimizations.

---

## 23. Union-Find (disjoint set)

**Answer:**
Union by rank + path compression; useful for connectivity and Kruskal's MST.

**Sample code:**
```java
Implement parent[], rank[] with find/union
```

**Complexity:** Inverse-Ackermann amortized

**Follow-up / Discussion:**
Use for dynamic connectivity.

---

## 24. Median of two sorted arrays (hard)

**Answer:**
Binary search on partitions of smaller array to find correct split; O(log min(m,n)).

**Sample code:**
```java
Complex partition algorithm
```

**Complexity:** O(log min(m,n))

**Follow-up / Discussion:**
Edge cases with empty arrays.

---

## 25. Regex matching (DP)

**Answer:**
DP over pattern and string with '*' and '.' semantics; use 2D DP table.

**Sample code:**
```java
dp[i][j] semantics
```

**Complexity:** O(nm)

**Follow-up / Discussion:**
Space optimized variants.

---

## 26. Expression evaluation (infix to postfix)

**Answer:**
Use Shunting-yard algorithm to parse with operator precedence and then evaluate postfix.

**Sample code:**
```java
Shunting-yard + stack eval
```

**Complexity:** O(n)

**Follow-up / Discussion:**
Support functions and unary operators.

---

## 27. Design question: choose algorithm for given constraints

**Answer:**
Practice selecting algorithm based on input size, memory constraints, and required complexity. Explain tradeoffs.

**Complexity:** Discussion example: when to prefer sorting vs hashing.

---

