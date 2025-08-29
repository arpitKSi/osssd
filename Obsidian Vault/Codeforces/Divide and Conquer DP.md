# 🧮 Divide and Conquer DP Optimization

## 📌 Overview
Divide and Conquer DP is an optimization technique that speeds up certain dynamic programming recurrences from **O(m × n²)** to **O(m × n × log n)**, under specific conditions.

---

## 📐 Problem Setup

We consider DP of the form:

```math
dp(i, j) = \min_{0 \leq k \leq j} \left\{ dp(i - 1, k - 1) + C(k, j) \right\}
````

- `dp(i, j)` = minimum cost to divide `j + 1` elements into `i + 1` groups
- `C(k, j)` = cost of assigning the range `[k, j]` as the last group

### Naive Time Complexity

- `m` rows × `n` columns
    
- Each cell does up to `n` work ⇒ **O(m × n²)**
    

---

## ⚡ Optimization Conditions

To optimize, we need the **Monotonicity of `opt(i, j)`**, where:

opt(i,j)=value of k that minimizes dp(i−1,k−1)+C(k,j)opt(i, j) = \text{value of } k \text{ that minimizes } dp(i - 1, k - 1) + C(k, j)

### ✅ Sufficient Condition: Quadrangle Inequality

C(a,c)+C(b,d)≤C(a,d)+C(b,c)for all a≤b≤c≤dC(a, c) + C(b, d) \leq C(a, d) + C(b, c) \quad \text{for all } a \leq b \leq c \leq d

If this holds, then:

opt(i,j)≤opt(i,j+1)opt(i, j) \leq opt(i, j + 1)

This means the optimal split point moves to the right or stays the same as `j` increases.

---

## 🧠 Intuition

- We're trying to find the optimal place to "cut" the previous partitions.
    
- If `opt(i, j)` is monotonic, we can **narrow down** the range of `k` as we compute across `j`.
    

---

## 🔧 Implementation Template (C++)

```cpp
int m, n;
vector<long long> dp_before, dp_cur;

long long C(int i, int j); // problem-specific cost function

void compute(int l, int r, int optl, int optr) {
    if (l > r) return;

    int mid = (l + r) / 2;
    pair<long long, int> best = {LLONG_MAX, -1};

    for (int k = optl; k <= min(mid, optr); k++) {
        long long val = (k ? dp_before[k - 1] : 0) + C(k, mid);
        if (val < best.first) {
            best = {val, k};
        }
    }

    dp_cur[mid] = best.first;
    int opt = best.second;

    compute(l, mid - 1, optl, opt);
    compute(mid + 1, r, opt, optr);
}

long long solve() {
    dp_before.assign(n, 0);
    dp_cur.assign(n, 0);

    for (int i = 0; i < n; i++)
        dp_before[i] = C(0, i); // base case

    for (int i = 1; i < m; i++) {
        compute(0, n - 1, 0, n - 1);
        dp_before = dp_cur;
    }

    return dp_before[n - 1];
}
```

---

## 🔍 Time Complexity

|Technique|Complexity|
|---|---|
|Naive DP|O(m × n²)|
|Divide & Conquer DP|**O(m × n × log n)**|

---

## 🧩 When to Use?

Use Divide and Conquer DP when:

- You have a DP of the form:
    
    dp(i,j)=min⁡k<jdp(i−1,k)+C(k,j)dp(i, j) = \min_{k < j} dp(i - 1, k) + C(k, j)
- The `C(k, j)` function satisfies:
    
    - Quadrangle inequality, OR
        
    - You can **prove `opt(i, j)` is monotonic**
        

---

## 🧠 Related Techniques

- 📉 **Convex Hull Trick** (for monotonic `j` with linear cost functions)
    
- 🔁 **Knuth Optimization** (also relies on quadrangle inequality, but for a different recurrence)
    

---

## 📘 Reference Problems

-  Divide an array into `k` segments with minimum sum cost
    
-  K-partitioning with prefix sum costs
    
-  String splitting with edit costs
    
-  Weighted interval scheduling with penalties
    

---

## 🏁 Summary

|Key Idea|Description|
|---|---|
|Monotonicity of `opt(i, j)`|Required for pruning `k` values|
|Divide and conquer on `j`|Recursive solve for middle, left, and right|
|Reduce search space|From `O(n)` to a narrow range|
|Resulting speed-up|From O(m × n²) → **O(m × n × log n)**|
