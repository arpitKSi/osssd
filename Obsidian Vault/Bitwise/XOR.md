The XOR of numbers from 1 to \( n \) is:

$$
\mathrm{XOR}(1 \ldots n) =
\begin{cases}
n & \text{if } n \equiv 0 \pmod{4} \\
1 & \text{if } n \equiv 1 \pmod{4} \\
n + 1 & \text{if } n \equiv 2 \pmod{4} \\
0 & \text{if } n \equiv 3 \pmod{4}
\end{cases}
$$
## For l to r:-

#### Property: $$ XOR(l…r)=XOR(1…r)⊕XOR(1…l−1) $$
