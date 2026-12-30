![82. Deletion Game Banner.png](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/82.%20Deletion%20Game%20Banner.png)  

# Deletion Game 🧹

> **Problem:** [Codeforces 2301A: Deletion Game](https://codeforces.com/contest/2301/problem/A)  
> **Round:** Good Bye 2026  
> **Topics:** greedy, brute force, sorting/order, constructive thinking  
> **Complexity:** O(n³) time, O(n) extra space

## Contents

1. [The problem](#the-problem)
2. [What the constraints tell us](#what-the-constraints-tell-us)
3. [A small example first](#a-small-example-first)
4. [The important observation](#the-important-observation)
5. [Why descending order works](#why-descending-order-works)
6. [From the idea to the loops](#from-the-idea-to-the-loops)
7. [Judge Yourself Arena](#judge-yourself-arena)
8. [The code](#the-code)
9. [Lessons to carry forward](#lessons-to-carry-forward)
10. [Bonus: a different way to think about the search](#bonus-a-different-way-to-think-about-the-search)

## The problem

Daniel has a board containing `n` **distinct positive integers**.

In one operation, he may choose two numbers `x` and `y` that are currently on the board and erase `x + y`, provided that `x + y` is also on the board. The same number may be chosen twice: `x = y` is allowed even though that number appears only once.

Daniel wants to erase as many numbers as possible. We need the maximum number of successful erasures.

The important detail is that erased numbers disappear permanently. A number that we want to use as a summand must still be on the board at that moment.

## What the constraints tell us

| The statement says | What it suggests |
|---|---|
| `n ≤ 30` | Even a cubic solution is small enough. |
| `a₁ < a₂ < ... < aₙ` | The numbers are distinct and already sorted in ascending order. We can use their indices as an order. |
| `1 ≤ aᵢ ≤ 100` | Values are small, but we do not need a frequency table. |
| `x` and `y` may be equal | Our pair search must include `j = k`. |

A direct search over every possible pair for every target takes at most cubic time. With only 30 numbers, that is easily manageable.

> **A useful habit:** do not optimize a tiny constraint before understanding the structure. First find a simple correct approach, then check whether the limits allow it.

## A small example first

Consider:

```text
2 4 5 7 9
```

Can each number be written as the sum of two *smaller numbers from the original board*?

| Target | One possible pair | Can it be erased? |
|---:|---:|:---:|
| `2` | No smaller numbers | No |
| `4` | `2 + 2` | Yes |
| `5` | No pair | No |
| `7` | `2 + 5` | Yes |
| `9` | `4 + 5` | Yes |

So the answer is **3**.

One valid order is:

1. Erase `9` using `4 + 5`.
2. Erase `7` using `2 + 5`.
3. Erase `4` using `2 + 2`.

Notice the order: the larger targets are removed first, while the smaller numbers remain available as building blocks.

![79. Descending Deletion Example.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/79.%20Descending%20Deletion%20Example.svg)

## The important observation

All numbers are positive. Therefore,

$$
x+y>x \quad\text{and}\quad x+y>y.
$$

That means **every number used to erase a target must be strictly smaller than that target**.

Since the array is sorted, if `a[i]` is erasable, its two summands must be somewhere in the prefix:

$$
a[i]=a[j]+a[k],\qquad 0\leq j\leq k<i.
$$

This gives us a simple test for every position `i`:

> Is there a pair of indices `j` and `k` before `i` whose values add up to `a[i]`?

If yes, count one erasure.

But there is still a question: **is it safe to count every such target?** Could an earlier operation erase one of its required summands?

That is exactly why the processing order matters.

## Why descending order works

Process targets from right to left: `n-1, n-2, ..., 1`.

Suppose we are currently checking `a[i]`.

- Any pair that forms `a[i]` uses only values with indices smaller than `i`.
- We have already considered only larger values.
- Therefore, none of these smaller values has been erased by our earlier decisions.
- So if a pair exists, we can erase `a[i]` right now.

After that, we move to the next smaller target. Its possible summands are even smaller, and they have not been erased either.

This means every target that has a valid pair can be erased, one after another, in descending order.

There is also a matching upper bound: **a number without such a pair can never be erased**, because any legal operation that erases it must use two smaller positive numbers that were on the board initially.

So:

1. Every erasable number must have a representation using two smaller original numbers.
2. Every number with such a representation can be erased when we process from largest to smallest.

The two statements together prove that counting these targets gives the maximum possible answer.

![81. Why Descending Order Works.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/81.%20Why%20Descending%20Order%20Works.svg)

## From the idea to the loops

We can translate the observation directly into three loops.

### 1. Choose the target

```cpp
for(int i{n-1},flag{1};i;--i,flag=1)
```

- `i` starts at the last index, the largest number.
- `i` decreases after each target.
- The condition `i` stops the loop when it reaches `0`. Index `0` cannot be erased because there is no smaller number before it.
- `flag` is reset to `1` for each new target.

### 2. Choose the first summand

```cpp
for(int j{};flag&&j<i;++j)
```

`j` ranges over indices strictly before `i`, because a summand must be smaller than the target.

The condition `flag` lets the loop stop as soon as a valid pair is found.

### 3. Choose the second summand

```cpp
for(int k{j};flag&&k<i;++k)
```

Why does `k` start at `j`, not `j+1`?

Because the statement explicitly allows choosing the same number twice. For example:

$$
2+2=4.
$$

Starting `k` at `j` checks both ordinary pairs and pairs where `j == k`. It also avoids checking the same unordered pair twice: `(j,k)` and `(k,j)` are equivalent for addition.

### 4. Count once and stop searching

```cpp
if(a[i]==a[j]+a[k])++ans,flag=0;
```

Once a pair is found:

- `ans` increases by one because this target can be erased.
- `flag` becomes `0`, so both inner loops stop.
- We do not need to find another pair for the same target. A target can be erased only once.

The `flag` is effectively a shared break condition for the two nested loops.

![80. Flag Stops the Search.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/80.%20Flag%20Stops%20the%20Search.svg)

## Judge Yourself Arena

Try each one before opening the answer.

**Round 1.** `1 2 3 4 5`

<details><summary>Show answer</summary>

**4.** The targets `2`, `3`, `4`, and `5` can be formed as `1+1`, `1+2`, `1+3` (or `2+2`), and `1+4` (or `2+3`), respectively. The number `1` cannot be erased.
</details>

**Round 2.** `2 3 6 8 11`

<details><summary>Show answer</summary>

**3.** `6 = 3+3`, `8 = 2+6`, and `11 = 3+8`. Process them in that descending order.
</details>

**Round 3.** `1 4 5 7 8`

<details><summary>Show answer</summary>

**2.** `5 = 1+4` and `8 = 4+4`. Neither `4` nor `7` can be formed from two smaller values in the set.
</details>

**Round 4.** `3 6 9`

<details><summary>Show answer</summary>

**2.** `6 = 3+3`, then `9 = 3+6`. The descending order keeps `3` and `6` available when needed.
</details>

**Boss round.** Why would processing from smallest to largest be dangerous?

<details><summary>Show answer</summary>

A smaller number may itself be erasable, but it could still be needed as a summand to erase a larger number. If we erase it first, we may destroy a useful building block. Descending order avoids that problem.
</details>

## The code

[Submission ID: 404088606](https://codeforces.com/contest/2301/submission/404088606)

```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    int t;
    cin>>t;
    while(t--){
        int n,ans{};
        cin>>n;
        
        vector<int>a(n);
        for(auto&ai:a)cin>>ai;

        for(int i{n-1},flag{1};i;--i,flag=1){
            for(int j{};flag&&j<i;++j){
                for(int k{j};flag&&k<i;++k){ 
                    if(a[i]==a[j]+a[k]){
                    	++ans,flag=0;
                    }
                }
            }
        }

        cout<<ans<<'\n';
    }

    return 0;
}
```

## Complexity analysis

For each target index `i`, we may examine all pairs `(j,k)` with:

$$
0\leq j\leq k<i.
$$

That is at most \(i(i+1)/2\) pairs for one target. Across all targets, the total is bounded by:

$$
\sum_{i=1}^{n-1}\frac{i(i+1)}{2}=O(n^3).
$$

The array stores `n` integers, and the loops use only a few variables:

- **Time:** \(O(n^3)\)
- **Extra space:** \(O(n)\), for the input array

With `n ≤ 30`, this is comfortably small.

## Lessons to carry forward

- **Positive sums have direction.** A sum is always larger than either summand. That can reveal a natural processing order.
- **Process dependants before their prerequisites.** Here, erase larger targets before smaller numbers that may be needed to build them.
- **Prove both directions of a greedy idea.** Show that every counted item can be selected, and that every valid solution is bounded by the count.
- **Do not forget equal choices.** When a problem permits `x = y`, make sure the search includes the diagonal case `j = k`.
- **Stop after finding one witness.** If the task asks whether a target is representable, a second representation adds no value.

## Bonus: a different way to think about the search

The three loops are intentionally direct. Since `n` is at most 30, there is no need to introduce a more complicated data structure.

Still, the mathematical condition can be viewed as a pair-sum lookup:

$$
\text{Does the prefix } a[0\ldots i-1]\text{ contain a pair summing to }a[i]?
$$

That perspective is useful in other problems involving two-sum, pair counting, and building larger values from smaller ones.

For this problem, the nested loops are a good fit: they mirror the proof almost line by line.

---

<p align="right">✍️ <b>Ace_Azimuth_Aviator</b></p>
