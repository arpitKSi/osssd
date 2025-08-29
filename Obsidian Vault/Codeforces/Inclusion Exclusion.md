# 🧮 Inclusion-Exclusion Principle with Bitmasking

## 📌 Goal

Count how many integers in a range `[l, r]` are **not divisible** by any of the given primes.

---

## 🎯 Problem Example

Given:

```cpp
primes = {2, 3, 5, 7}
```

Find how many integers in `[l, r]` are **not divisible** by any of these primes.

---

## 🧠 Key Idea: Inclusion-Exclusion Principle (IEP)

We want:

```text
Count of numbers NOT divisible by any of the primes
= Total numbers - Numbers divisible by at least one prime
```

To compute the number of integers divisible by **at least one** prime, we use:

```
|A ∪ B ∪ C ∪ D| = 
  + |A| + |B| + |C| + |D|
  - |A ∩ B| - |A ∩ C| - ...
  + |A ∩ B ∩ C| + ...
  - |A ∩ B ∩ C ∩ D|
```

Where:

- `A` = multiples of 2
- `B` = multiples of 3
- etc.

---

## 🧮 Formula

For all **non-empty subsets** of the prime list:

1. Calculate the **LCM** of the subset.
2. Count how many numbers in `[l, r]` are divisible by that LCM.
3. Add the count if the subset size is odd, subtract if even.

---

## 🔄 Bitmasking for Subsets

To iterate through all subsets of `primes = {2, 3, 5, 7}`:

```cpp
for (int mask = 1; mask < (1 << n); ++mask)
```

- `mask = 1` (0001) → subset = {2}
- `mask = 3` (0011) → subset = {2,3}
- `mask = 15` (1111) → subset = {2,3,5,7}

Use each bit to decide whether to include a prime.

---

## 🧱 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

vector<int> primes = {2, 3, 5, 7};

int count_multiples(int l, int r, int x) {
    return r / x - (l - 1) / x;
}

void solve() {
    int l, r;
    cin >> l >> r;
    int n = primes.size();
    int nt = 0;

    // Loop over all non-empty subsets
    for (int mask = 1; mask < (1 << n); ++mask) {
        int lcm = 1;
        int bits = 0;
        for (int i = 0; i < n; ++i) {
            if (mask & (1 << i)) {
                lcm = lcm * primes[i] / __gcd(lcm, primes[i]);
                bits++;
            }
        }
        int cnt = count_multiples(l, r, lcm);
        if (bits % 2 == 1) nt += cnt; // odd: add
        else nt -= cnt;              // even: subtract
    }

    cout << (r - l + 1) - nt << endl;
}
```

---

## 🧪 Example

```text
l = 1, r = 20
primes = {2, 3, 5, 7}

Divisible by 2,3,5 or 7:
  2,3,4,5,6,7,8,9,10,12,14,15,16,18,20 (15 values)

Total numbers = 20
Answer = 20 - 15 = 5

Not divisible by any = 1,11,13,17,19
```

---

## 🔍 Summary

|Term|Meaning|
|---|---|
|`mask`|A binary number representing a subset of primes|
|`bits`|Number of primes in the subset|
|`lcm`|Least Common Multiple of primes in the subset|
|`count_multiples`|Counts how many numbers in `[l, r]` are divisible by `lcm`|
|`nt`|Total count of numbers divisible by at least one prime|

---

## 🧰 Tips

- Always **start `mask` from 1** to skip the empty subset.
- Use `__gcd(a, b)` to avoid integer overflows in LCM calculation.
- This method works for up to ~15 primes (2^15 subsets = 32,768).

---
