![A rabbit leaping over a haystack](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/70.%20A%20rabbit%20leaping%20over%20a%20haystack.svg)
# Big Jumps 🐇  

> **Problem:** [Codeforces 2295D: Big Jumps](https://codeforces.com/contest/2295/problem/D)  
> **Round:** 1140 (Div. 3)  
> **Topics:** constructive thinking, pattern recognition, integer overflow  
> **Complexity:** O(n) time, O(1) extra memory besides the string

## Contents
1. [The problem](#the-problem)
2. [What the limits tell us](#what-the-limits-tell-us)
3. [Simulate the small case](#simulate-the-small-case)
4. [Why powers of two decide everything](#why-powers-of-two-decide-everything)
5. [Pattern and action](#pattern-and-action)
6. [Judge Yourself Arena](#judge-yourself-arena)
7. [The code](#the-code)
8. [The int trap](#the-int-trap)
9. [Lessons to carry forward](#lessons-to-carry-forward)
10. [Bonus and practice](#bonus-and-practice)

## The problem

You start at (0, 0). You get a string of `L`, `R`, `U`, `D`. At step `i` (counting from 0) you:

1. **mark** the point you are standing on, then
2. **jump** `2^i` units in direction `s_i`.

Every time a jump flies **over** an already marked point, you score 1. The start and end of a jump do not count as "over". Find the total score.

## What the limits tell us

| The statement says | What it really means |
|---|---|
| n ≤ 2·10⁵ | The last jump can be about 2^200000, a number with over 60,000 digits. We cannot store coordinates, so we never compute `2^i`. |
| sum of n ≤ 2·10⁵ | One pass over each string is plenty. |
| 1 second | Checking every old point on every jump is about n²/2 = 2·10¹⁰ checks. Too slow. |

> [!TIP]
> When a statement contains impossibly large numbers, the answer usually depends only on their **signs, order or pattern**.

## Simulate the small case

Take `LLRRL`. Jump lengths are 1, 2, 4, 8, 16, and everything stays on one line.

![Simulation of LLRRL with a jumping rabbit](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/71.%20Simulation%20of%20LLRRL%20with%20a%20jumping%20rabbit.svg)

| i | move | from → to | marked points flown over | total |
|---|---|---|---|---|
| 0 | L 1 | 0 → −1 | none | 0 |
| 1 | L 2 | −1 → −3 | none | 0 |
| 2 | R 4 | −3 → 1 | −1, 0 | 2 |
| 3 | R 8 | 1 → 9 | none | 2 |
| 4 | L 16 | 9 → −7 | 1, 0, −1, −3 | 6 |

Points are passed only when the direction **reverses**, and then *all* points of the current straight run get passed.

## Why powers of two decide everything

One fact drives the whole problem:

The earlier jumps form a **geometric progression (GP)**:

$$S = 1 + 2 + 4 + \cdots + 2^{i-1}$$

The first term is $a = 1$, the common ratio is $r = 2$, and there are $n = i$ terms. So:

$$S = \frac{a(r^n - 1)}{r - 1} = \frac{1 \cdot (2^i - 1)}{2 - 1} = 2^i - 1$$

**Without the formula:** double the sum, then subtract the original.

```math
\begin{array}{rcrrrrrr}
2S & = &   & 2 & + 4 & + \cdots & + 2^{i-1} & + 2^i \\
S  & = & 1 & + 2 & + 4 & + \cdots & + 2^{i-1} &
\end{array}
```

Everything from 2 to $`2^{i-1}`$ appears in both rows, so it cancels:

```math
\boxed{S = 2S - S = 2^i - 1}
```

For example, with four terms:

```math
1 + 2 + 4 + 8 = 15 = 2^4 - 1
```

The jump of length `2^i` is longer than **all earlier jumps put together**.

**1. Which side are the old points on?** The last jump (`2^(i-1)`) is bigger than everything before it combined. So all old points of the run lie *behind* that last jump's direction. Only a jump going **back** can fly over them.

**2. Is the new jump long enough?** Yes, always. Every old point is at most `2^i - 1` away.

**3. Why does a turn erase the past?** Once you move vertically, you leave the old horizontal line by `2^k`. To return to that line, the other vertical moves would have to add up to exactly `2^k`. Smaller jumps are too small even all together, and a bigger jump overshoots by more than the smaller ones can repair. So those old points are **never** collinear with you again. The same holds with horizontal and vertical swapped.

![A turn removes old points: RRUD](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/72.%20A%20turn%20removes%20old%20points%20RRUD.svg)

In `RRUD`, the final `D` reverses the `U`. It passes only **C**. Points A and B are on a line we have left for good.

So we need just one number: **how many marked points are on my current line, behind me**. That is the length of the current same-axis run.

## Pattern and action

Look only at two neighbouring characters.

| Previous, current | Add to `ans` | `passed` |
|---|---|---|
| `LR` `RL` `UD` `DU` (reversal) | `passed` | +1 |
| `LL` `RR` `UU` `DD` (straight) | nothing | +1 |
| anything else (turn) | nothing | reset to 1 |

```mermaid
flowchart TD
    A["Compare previous and current letter"] --> B{"Same axis?"}
    B -- "No, a turn" --> C["passed = 1"]
    B -- Yes --> D{"Opposite direction?"}
    D -- Yes --> E["ans += passed, then passed + 1"]
    D -- No --> F["passed + 1"]
```

## Judge Yourself Arena

Decide on paper first. Open the answer only after you commit.

**Round 1.** `LLLR`
<details><summary>Show answer</summary>

**3.** Three straight steps build a run of 3, then the reversal collects all of them.
</details>

**Round 2.** `RRULR`
<details><summary>Show answer</summary>

**1.** `U` is a turn and `L` is another turn, so the first points are gone. Only the final `LR` reversal scores, with a run of 1.
</details>

**Round 3.** `UDUUD`
<details><summary>Show answer</summary>

**7.** UD: +1, DU: +2, UU: +0, UD: +4.
</details>

**Round 4.** `RRRLUDU`
<details><summary>Show answer</summary>

**6.** RL gives +3. LU is a turn, so reset. UD gives +1 and DU gives +2.
</details>

**Boss round.** A string `LRLR...` has length 100000. Is `int` enough for the answer?
<details><summary>Show answer</summary>

**No.** The answer is 1 + 2 + ... + 99999 = 4,999,950,000, more than double the `int` limit.
</details>

## The code  
[Submission ID: 402063980](https://codeforces.com/contest/2295/submission/402063980)

```cpp
#include<bits/stdc++.h>
using namespace std;

int main(){
    int t;
    cin>>t;
    
    while(t--){
        int n;
        string s;
        cin>>n>>s;

        long long ans{};
        for(int i{1},run{1};i<n;++i)
            if(s[i-1]=='L'&&s[i]=='R')ans+=run++;
            else if(s[i-1]=='R'&&s[i]=='L')ans+=run++;
            else if(s[i-1]=='U'&&s[i]=='D')ans+=run++;
            else if(s[i-1]=='D'&&s[i]=='U')ans+=run++;
            else if(s[i-1]=='L'&&s[i]=='L')run++;
            else if(s[i-1]=='R'&&s[i]=='R')run++;
            else if(s[i-1]=='U'&&s[i]=='U')run++;
            else if(s[i-1]=='D'&&s[i]=='D')run++;
            else run=1;
        
        cout<<ans<<'\n';
    }

    return 0;
}
```

**Two small beauties**

- `ans+=run++` does two jobs at once: it adds the **old** value, then increases it.
- There is no `pow`, no `1<<i`, no coordinates. The giant numbers stay in the proof and never enter the program.
![Giant numbers stay in the proof](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/74.%20Giant%20numbers%20stay%20in%20the%20proof.svg)

## The int trap

![A fish's eggs overflowing a small pond](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/73.%20A%20fish's%20eggs%20overflowing%20a%20small%20pond.svg)

Each value of `raun` is at most 200,000, so it fits easily in `int`. The trap is that `ans` **keeps adding them**.

```text
worst case (LRLR...):  ans = n(n-1)/2 = 19,999,900,000
int can hold at most:                    2,147,483,647
```

```cpp
int ans{};        // ❌ overflows once the run reaches 65,536
long long ans{};  // ✅ holds up to about 9.2 * 10^18
```

> [!WARNING]
> Signed overflow is undefined behaviour in C++. In practice the value often wraps around: a true total of 10,009,451,155 shows up as 1,419,516,563 (exactly 2 · 2³² less). It can look like a logic bug, because small tests still pass.

**A ten-second habit:** before choosing a type, ask *"How many times do I add, and how big can each addition be?"*
![The ten-second habit before choosing a type](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/75.%20The%20ten-second%20habit%20before%20choosing%20a%20type.svg)

## Lessons to carry forward

- **Bound the total, not only each term.** Counting pairs, subarrays or running sums usually needs `long long`.
- **A power of two beats all smaller powers combined.** This helps with signs of ± sums, bitmasks and greedy choices from the highest bit.
- **Keep only what affects the future.** Here the whole history shrinks to one counter.
- **A tiny "No" matters.** A single turn resets everything, so test turns separately.

## Bonus and practice

The eight branches can also be written by axis ([Submission ID: 402065600](https://codeforces.com/contest/2295/submission/402065600)):

```cpp
#include<bits/stdc++.h>
using namespace std;

int main(){
    int t;
    cin>>t;
    
    while(t--){
        int n;
        string s;
        cin>>n>>s;

        long long ans{};
        auto flat=[](char c){return c=='L'||c=='R';};
        for(int i{1},run{1};i<n;++i){
            if(flat(s[i-1])!=flat(s[i]))run=1;  // turn
            else{
                if(s[i-1]!=s[i])ans+=run;       // reversal
                ++run;                          // straight
            }
        }
        
        cout<<ans<<'\n';
    }

    return 0;
}
```

| Practice problem | Idea it trains |
|---|---|
| [2295D: Big Jumps](https://codeforces.com/contest/2295/problem/D) | re-solve from memory in a week |
| TBA | run-length counting |
| TBA | dominance of powers of two |

  
> 🎬 **Enjoy the upsolve video:** [Watch it on YouTube](https://www.youtube.com/watch?v=XebNqoAPWbI)![76. Youtube Thumbnail 2295D](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/76.%20Youtube%20Thumbnail%202295D.png)

___
<p align="right">✍️ <b>Ace_Azimuth_Aviator</b></p>
