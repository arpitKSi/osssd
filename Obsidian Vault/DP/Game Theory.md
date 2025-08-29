https://cses.fi/problemset/task/1097
# 📝 Study Note: Optimal Game Strategy (Two Players Picking Ends)

## 📌 Problem Statement

You are given a list of `n` integers. Two players play alternately. On each turn, a player removes either the **first or last** number from the list, and adds that number to their score.  
Both players play **optimally** to **maximize their own score**.

You must determine the **maximum score** the **first player** can obtain.

---

## ✅ Constraints

- `1 ≤ n ≤ 5000`
    
- `-10^9 ≤ a[i] ≤ 10^9`
    

---

## 💡 Key Insight

This is a classic **two-player game theory** problem. Since both players are playing optimally, we must anticipate how the **opponent will respond** to every move.

We can model this with **Dynamic Programming** by computing outcomes for every subarray `[l, r]` of the array.

---

## 🧠 Dynamic Programming Approach

### State Definition:

Let:

```
dp[l][r] = the maximum score difference (current player - opponent)
           when it's the current player's turn and array range is [l..r]
```

### Recurrence Relation:

At any point, the current player can choose:

1. The **left end** (`a[l]`) → opponent now plays on `[l+1, r]`
    
2. The **right end** (`a[r]`) → opponent now plays on `[l, r-1]`
    

We assume opponent also plays optimally, and try to maximize the current player's advantage:

```
dp[l][r] = max(
    a[l] - dp[l+1][r],   // pick left, opponent plays optimally after
    a[r] - dp[l][r-1]    // pick right, opponent plays optimally after
)
```

### Base Case:

When `l == r`, only one element remains:

```
dp[l][l] = a[l]
```

---

## 🎯 Final Answer:

Let `total = sum of all a[i]`

Let `diff = dp[0][n-1]` (score difference when the first player starts)

Then:

```
First player's score = (total + diff) / 2
```

Why? Because:

- total = player1 + player2
    
- diff = player1 - player2  
    ⇒ Solving gives player1 = (total + diff) / 2
    

---

## 🧮 Time and Space Complexity

- **Time:** `O(n^2)` (all subarrays)
    
- **Space:** `O(n^2)` (can be optimized to `O(n)`)
    

---

## ✅ Code (Full DP Version)

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

int32_t main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);

  int n;
  cin >> n;
  vector<int> a(n);
  for (int &x : a) cin >> x;

  vector<vector<int>> dp(n, vector<int>(n));
  for (int i = 0; i < n; ++i)
    dp[i][i] = a[i];

  for (int len = 2; len <= n; ++len) {
    for (int l = 0; l + len - 1 < n; ++l) {
      int r = l + len - 1;
      dp[l][r] = max(a[l] - dp[l + 1][r], a[r] - dp[l][r - 1]);
    }
  }

  int total = accumulate(a.begin(), a.end(), 0LL);
  int diff = dp[0][n - 1];
  cout << (total + diff) / 2 << '\n';

  return 0;
}
```

---

## 🧠 Intuition Summary:

- Don't track individual scores; track the **difference** between current player and opponent.
    
- The `dp[l][r]` represents the best possible **net advantage** from a subarray.
    
- First player wants to **maximize this difference**, anticipating that the second player will minimize it.
    
- Final formula gives back actual score from the difference.
    

---

## 🔁 Optional: Recursive Memoized Version

If you prefer top-down recursion:

```cpp
map<pair<int, int>, int> memo;
int solve(int l, int r, const vector<int> &a) {
  if (l == r) return a[l];
  if (memo.count({l, r})) return memo[{l, r}];
  return memo[{l, r}] = max(a[l] - solve(l + 1, r, a), a[r] - solve(l, r - 1, a));
}
```

---
