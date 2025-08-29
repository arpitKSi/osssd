# 🎒 Knapsack DP — Complete Guide

A reference for identifying and solving **Knapsack-style Dynamic Programming (DP)** problems. Includes recognition patterns, transitions, variants, templates, and practice problems — all in one sheet.

---

## 🧠 How to Recognize a Knapsack Problem

- Problem involves **making decisions** for each item: take or skip.
- There’s a **constraint** (capacity, cost, weight, time, etc.).
- Items often have a **value** and **cost/weight**.
- You're asked to **maximize** or **minimize** something.
- Can be modeled as DP with **(index, capacity/target)** state.

---

## 🗂️ Knapsack Variants and DP Transitions

---

### 1. 🎒 0/1 Knapsack

- Use each item **at most once**.
- Maximize total value without exceeding capacity.

**State:**
`dp[i][w] = max value using first i items with capacity w

**Transition:**
if weight`[i] <= w:
    `dp[i][w] = max(dp[i-1][w], dp[i-1][w - weight[i]] + value[i])
else:
    `dp[i][w] = dp[i-1][w]

**Space Optimized:**
`for i in range(n):
    `for w in reversed(range(weight[i], capacity + 1)):
        `dp[w] = max(dp[w], dp[w - weight[i]] + value[i])

---

### 2. 🔁 Unbounded Knapsack

- Items can be used **unlimited times**.

**State:**
`dp[w] = max value for total capacity w

**Transition:**

```
for i in range(n):
    for w in range(weight[i], capacity + 1):
        dp[w] = max(dp[w], dp[w - weight[i]] + value[i])
```
---

### 3. 🔢 Bounded Knapsack

- Each item has a **limited quantity**.

**Transition:**
for i in range(n):
    for k in range(1, count[i] + 1):
        for w in reversed(range(k * weight[i], capacity + 1)):
            dp[w] = max(dp[w], dp[w - k * weight[i]] + k * value[i])

> Can be optimized using **binary decomposition**.

---

## 🧮 Related Knapsack-Like Problems

---

### 🎯 Subset Sum

- Can a subset sum to the target?

**State:**
dp[sum] = True if sum is achievable

**Transition:**
dp[s] = dp[s] or dp[s - nums[i]]

---

### 🟰 Partition Equal Subset Sum

- Same as Subset Sum with target = total_sum // 2

---

### ➕➖ Target Sum

- Use + and - on elements to reach a target.

**Offset needed for negatives.**

**State:**
dp[i][s + offset] = ways to reach sum s with first i elements

**Transition:**
dp[i][s + offset] = dp[i-1][s - nums[i] + offset] + dp[i-1][s + nums[i] + offset]

---

### 💰 Coin Change (Minimum Coins)

- Find the fewest number of coins to make a target amount.

**State:**
dp[a] = min number of coins to make amount a

**Transition:**
for coin in coins:
    for a in range(coin, amount + 1):
        dp[a] = min(dp[a], dp[a - coin] + 1)

---

### 💰 Coin Change II (Ways to Make Amount)

- Count number of ways to make a target amount.

**State:**
dp[a] = number of ways to make amount a

**Transition:**
for coin in coins:
    for a in range(coin, amount + 1):
        dp[a] += dp[a - coin]

---

## 📦 State Summary Table

| Problem Type        | State                | Transition / Idea                             |
|---------------------|----------------------|-----------------------------------------------|
| 0/1 Knapsack        | dp[i][w]             | max(skip, take)                               |
| Unbounded Knapsack  | dp[w]                | repeat item use allowed                       |
| Bounded Knapsack    | dp[w] + count[i]     | simulate count or binary split                |
| Subset Sum          | dp[sum]              | dp[s] = dp[s] or dp[s - x]                    |
| Target Sum          | dp[i][sum + offset]  | Add or subtract value                         |
| Coin Change (min)   | dp[amount]           | dp[a] = min(dp[a], dp[a - coin] + 1)          |
| Coin Change II      | dp[amount]           | dp[a] += dp[a - coin]                         |

---

## 🔍 Recognition Checklist

- [ ] Do you need to **pick items** from a list?
- [ ] Is there a **limit or capacity** involved?
- [ ] Is the goal to **maximize/minimize**?
- [ ] Are there **repeatable items** or **one-time choices**?
- [ ] Can it be modeled using **(index, capacity/target)**?

---

## 📌 Template: Classic 0/1 Knapsack

```python
dp = [[0] * (W + 1) for _ in range(n + 1)]

for i in range(1, n + 1):
    for w in range(W + 1):
        if weight[i-1] <= w:
            dp[i][w] = max(dp[i-1][w], dp[i-1][w - weight[i-1]] + value[i-1])
        else:
            dp[i][w] = dp[i-1][w]
```

---

## 🧪 Practice Problems

### ✅ Leetcode
- [ ] [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/)
- [ ] [494. Target Sum](https://leetcode.com/problems/target-sum/)
- [ ] [322. Coin Change](https://leetcode.com/problems/coin-change/)
- [ ] [518. Coin Change II](https://leetcode.com/problems/coin-change-ii/)
- [ ] [1049. Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/)
- [ ] [474. Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/)

### 🏁 AtCoder Educational DP Contest
- [ ] [D - Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d)
- [ ] [E - Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e)
- [ ] [F - LCS](https://atcoder.jp/contests/dp/tasks/dp_f)
- [ ] [G - Longest Path](https://atcoder.jp/contests/dp/tasks/dp_g)

---

## 🧾 Final Summary

| Knapsack Type | Description                         | Goal                         | Example Problem                        |
|---------------|-------------------------------------|------------------------------|----------------------------------------|
| 0/1           | Pick each item once                 | Maximize value               | Leetcode 416, AtCoder DP D             |
| Unbounded     | Unlimited item use                  | Maximize value               | Coin Change II                         |
| Bounded       | Limited quantity per item           | Maximize value               | Custom input (count array)             |
| Subset Sum    | Reach exact sum with subset         | Boolean (True/False)         | Leetcode 416                           |
| Target Sum    | +/- signs to reach target           | Count of expressions         | Leetcode 494                           |
| Coin Change   | Use coins to form target            | Min coins / # of ways        | Leetcode 322 / 518                     |

---
# ✅ End of Knapsack DP Notes
```

```python
for i in range(n):
    for w in range(weight[i], capacity + 1):
        dp[w] = max(dp[w], dp[w - weight[i]] + value[i])
```

---

### 3. Bounded Knapsack

- Each item can be used **a limited number of times**.
    

**Transition (basic):**

```python
for i in range(n):
    for k in range(1, count[i] + 1):
        for w in reversed(range(k * weight[i], capacity + 1)):
            dp[w] = max(dp[w], dp[w - k * weight[i]] + k * value[i])
```

> ✅ Can be optimized using **binary splitting** (grouping items in powers of 2).

---

## 🧮 Related Problems with Knapsack Flavor

### 🎯 Subset Sum

- Can we form a specific sum using a subset?
    

**State:**

```
dp[sum] = True/False
```

**Transition:**

```python
dp[s] = dp[s] or dp[s - nums[i]]
```

---

### 🟰 Partition Equal Subset Sum

- Subset Sum with `target = total_sum // 2`.
    

---

### ➕➖ Target Sum

- Use + or - signs to reach a given target.
    

**Offset to handle negatives:**

```
offset = total sum
dp[i][s + offset] = ways to reach sum s with first i numbers
```

**Transition:**

```python
dp[i][s + offset] = dp[i-1][s - nums[i] + offset] + dp[i-1][s + nums[i] + offset]
```

---

### 💰 Coin Change (Minimum Coins)

- Fewest coins to reach a given amount.
    

**State:**

```
dp[amount] = min number of coins to make that amount
```

**Transition:**

```python
dp[a] = min(dp[a], dp[a - coin] + 1)
```

---

### 💰 Coin Change II (Number of Ways)

- Count how many ways to reach a target amount.
    

**Transition:**

```python
for coin in coins:
    for a in range(coin, amount + 1):
        dp[a] += dp[a - coin]
```

---

## 📦 State Design Overview

|Problem Type|State|Transition/Idea|
|---|---|---|
|0/1 Knapsack|`dp[i][w]`|max of skip or take|
|Unbounded Knapsack|`dp[w]`|repeat usage allowed|
|Bounded Knapsack|`dp[w]`|simulate or binary split|
|Subset Sum|`dp[sum]`|`dp[s] = dp[s] or dp[s - x]`|
|Target Sum|`dp[i][sum+off]`|add or subtract each value|
|Coin Change (min)|`dp[amount]`|`dp[a] = min(dp[a], dp[a - coin] + 1)`|
|Coin Change II|`dp[amount]`|`dp[a] += dp[a - coin]`|

---

## 🧠 Recognition Checklist

-  Are you choosing items from a list?
    
-  Is there a constraint like weight, cost, or total sum?
    
-  Do you have to maximize or minimize something?
    
-  Can the problem be modeled using `(index, capacity/target)`?
    
-  Are there "use once" or "use many times" instructions?
    

---

## 📌 Template: 0/1 Knapsack (Bottom-Up)

```python
dp = [[0] * (W + 1) for _ in range(n + 1)]

for i in range(1, n + 1):
    for w in range(W + 1):
        if weight[i-1] <= w:
            dp[i][w] = max(dp[i-1][w], dp[i-1][w - weight[i-1]] + value[i-1])
        else:
            dp[i][w] = dp[i-1][w]
```

---

## 🧪 Practice Problems

### 🔁 Classic / Core

-  [Leetcode 416: Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/)
    
-  [Leetcode 494: Target Sum](https://leetcode.com/problems/target-sum/)
    
-  [Leetcode 322: Coin Change](https://leetcode.com/problems/coin-change/)
    
-  [Leetcode 518: Coin Change II](https://leetcode.com/problems/coin-change-ii/)
    
-  [Leetcode 1049: Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/)
    
-  [Leetcode 474: Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/)
    

### 🏁 AtCoder Educational DP Contest

-  [D - Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d)
    
-  [E - Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e)
    
-  [F - LCS (related to string DP)](https://atcoder.jp/contests/dp/tasks/dp_f)
    
-  [G - Longest Path (graph DP)](https://atcoder.jp/contests/dp/tasks/dp_g)
    

---

## 🧾 Final Summary

|Type|Use-Case|Key Idea|
|---|---|---|
|0/1 Knapsack|Max value from items with weight limit|Pick or skip|
|Unbounded|Max value with unlimited item reuse|Repeat allowed|
|Bounded|Max value with limited usage per item|Use count or split|
|Subset Sum|Can target sum be made?|Boolean subset|
|Target Sum|Use +/- to reach a sum|Signed subset tracking|
|Coin Change|Min coins or number of ways to form amount|Greedy + DP|

---
