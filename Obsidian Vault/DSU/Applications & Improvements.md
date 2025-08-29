# 🧩 Disjoint Set Union (DSU) – Applications & Improvements

## 🔧 Core Operations

- **make_set(x)** – Initialize a new set containing `x`.
    
- **find_set(x)** – Find the representative (root) of the set containing `x`.
    
- **union_sets(a, b)** – Merge the sets containing `a` and `b`.
    

> ⚙️ Optimizations:
> 
> - **Path compression** (speeds up `find_set`)
>     
> - **Union by size/rank** (attach smaller tree to larger)
>     

> ⏱️ Time Complexity: **O(α(n))** per operation (inverse Ackermann, nearly constant)

---

## 📌 Applications

### 1. 🕸️ Connected Components in a Graph

- Use DSU to check if two nodes are in the same component.
    
- Applies to **Kruskal’s Algorithm**: speeds it up to `O(m log n)`.
    

---

### 2. 🖼️ Connected Components in an Image

- Treat white pixels as nodes and connect neighbors.
    
- Can process row-by-row using `O(min(n, m))` memory.
    

---

### 3. 📏 Store Additional Information

- Example: **Size of each set**
    
- Store extra data in the representative node (e.g., min, max, sum, etc.)
    

---

### 4. 🎨 Painting Subarrays (Offline)

- Queries of type `(l, r, c)` to paint subarray with color `c`.
    
- Process in reverse order.
    
- Use DSU to skip already-painted cells.
    
- Time: `O(log n)` or `O(α(n))` with extra optimizations.
    

```cpp
for (int v = find_set(l); v <= r; v = find_set(v)) {
    answer[v] = c;
    parent[v] = v + 1;
}
```

---

### 5. 📐 Distance to Set Leader

- Store `(parent, distance_to_parent)` in each node.
    
- Allows efficient path compression **and** distance tracking.
    

---

### 6. ♻️ Parity in Paths (Online Bipartiteness)

- Check if component is bipartite as edges are added.
    
- Store parity of path length to root.
    
- Key Formula (XOR): `t = x ⊕ y ⊕ 1`
    

```cpp
if (x == y) bipartite[root] = false; // odd cycle
```

---

### 7. 🧮 Offline Range Minimum Query (Arpa’s Trick)

- Given `a[]`, answer queries `(L, R)` for min in segment.
    
- Process array left-to-right, use DSU to jump to next smaller element.
    
- Time: `O(α(n))` average.
    

---

### 8. 🌳 Offline LCA in Trees

- Tarjan’s Algorithm using DSU to find LCA efficiently.
    
- Useful for multiple LCA queries.
    

---

### 9. 📜 Explicit List Representation

- Store each set as a list.
    
- Always merge **smaller list into larger**.
    
- Time: `O(m + n log n)`
    

```cpp
if (lst[a].size() < lst[b].size()) swap(a, b);
```

---

### 10. 🌲 Merge Value Sets in Subtrees

- Each node has a set of values (e.g. leaf values).
    
- Use DFS to merge sets from children.
    
- Merge smaller set into larger: `O(n log² n)`
    

---

### 11. 🌉 Online Bridge Finding

- Maintain both compressed (`parent[]`) and uncompressed (`real_parent[]`) trees.
    
- Re-root smaller tree during edge additions.
    
- Time remains `O(α(n))` average.
    

---

## 🧠 Key Insights

- DSU is incredibly flexible and can be extended with:
    
    - Distance tracking
        
    - Parity tracking
        
    - Explicit set tracking
        
    - Integration with DFS/stack logic
        
- Offline problems often benefit the most (preprocessing all queries)
    

---
