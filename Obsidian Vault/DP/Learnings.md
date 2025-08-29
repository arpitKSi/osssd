---

## 🧾 Summary of Mistakes and Learnings

---

### ✅ **1. 0/1 Knapsack (with weights and values)**

#### ❌ Mistake:

- You accessed `we[i]` instead of `we[i-1]` inside the DP logic.
    
- You initialized `dp[0][0] = 0`, but didn’t initialize the rest of the first row properly.
    

#### ✅ Learning:

- Always access `v[i-1]` and `we[i-1]` when looping `i` from `1 to n` (1-based DP).
    
- Initialize `dp[0][*] = 0` for all capacities — this means with 0 items, max value is 0 for any weight.
    

```cpp
if (j >= we[i - 1])
    dp[i][j] = max(dp[i][j], dp[i - 1][j - we[i - 1]] + v[i - 1]);
```

---

### ✅ **2. Coin Change (Combinations vs Permutations)**

#### ❌ Mistake:

- You used the wrong loop order for counting **permutations**.
    
- You reused 2D DP format where only 1D DP was needed.
    
- You didn't properly initialize `dp[0] = 1` for base case.
    

#### ✅ Learning:

- **For permutations**, outer loop should be `sum` and inner loop should be `coin`.
    
- For **combinations**, reverse the loop order.
    
- Use 1D DP (`dp[k+1]`) for optimized memory.
    

```cpp
dp[0] = 1;
for (int sum = 1; sum <= k; ++sum)
    for (int i = 0; i < n; ++i)
        if (sum >= v[i])
            dp[sum] += dp[sum - v[i]];
```

---

### ✅ **3. Frog Jump with Variable K (Min Cost DP)**

#### ❌ Mistake:

- Wrong loop index handling.
    
- Logic for picking previous stones within `k` jumps was off.
    
- Used `min(j-1, n-1)` and `dp[i - idx]` incorrectly (led to accessing wrong or out-of-bounds indices).
    

#### ✅ Learning:

- You must loop over all valid `j` from `1 to k`, and for `i-j ≥ 0`:
    

```cpp
for (int j = 1; j <= k; ++j) {
    if (i - j >= 0)
        dp[i] = min(dp[i], dp[i - j] + abs(v[i] - v[i - j]));
}
```

- Always initialize `dp[i] = INF` before transitions.
    

---

### ✅ **4. Minimum Coins (Classic DP)**

#### ❌ Mistake:

- Wrong use of `dp[j] = min(dp[j-v[i]], dp[j]);` which doesn't update correctly.
    
- Didn't set `dp[0] = 0`.
    
- Inner logic was not assigning `dp[j] = min(dp[j], dp[j - coin] + 1)`.
    

#### ✅ Learning:

- This is a classical **unbounded knapsack** for minimization:
    

```cpp
dp[0] = 0;
for (int i = 0; i < n; ++i)
    for (int j = v[i]; j <= k; ++j)
        dp[j] = min(dp[j], dp[j - v[i]] + 1);
```

---

### ✅ **5. Removing Digits (CSES)**

#### ❌ Mistake:

- You used `while (n)` loop but didn’t decrement `n`.
    
- Wrong update: `dp[temp - k] = min(...)` — this doesn't work as `temp - k` isn't a valid transition from `n`.
    

#### ✅ Learning:

- Use classic bottom-up DP:
    

```cpp
dp[0] = 0;
for (int i = 1; i <= n; ++i) {
    int temp = i;
    while (temp) {
        int d = temp % 10;
        temp /= 10;
        if (d != 0)
            dp[i] = min(dp[i], dp[i - d] + 1);
    }
}
```

---

## 📌 General Best Practices You Learned

1. **Always initialize base cases properly** in DP (`dp[0]`, `dp[0][0]`, etc.).
    
2. **Be careful with index shifts** (`v[i]` vs `v[i-1]`).
    
3. Use **1D DP when possible** to save memory and optimize runtime.
    
4. Understand **loop ordering** for permutations vs combinations.
    
5. Don't mix **state indices** with temporary variables (`temp - k` isn't always valid).
    
6. When in doubt, **trace small input cases** by hand to debug transitions.
    
7. Always re-initialize or reset DP arrays **inside the `solve()` function** to avoid stale values in multiple test cases.
    

---

Would you like me to turn this into a neat PDF or markdown file you can save or print?