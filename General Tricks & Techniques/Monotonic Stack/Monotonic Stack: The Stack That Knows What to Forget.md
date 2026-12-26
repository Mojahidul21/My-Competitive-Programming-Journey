# Monotonic Stack: The Stack That Knows What to Forget

> **Category:** Technique Article  
> **Tags:** `stack`, `monotonic-stack`, `amortized-analysis`, `next-greater-element`, `histogram`  
> **Difficulty to learn:** Medium  
> **Prerequisites:** [Stacks](#stacks) (basic LIFO operations)  
> **Time complexity of the technique:** O(n)  
> **Related entries:** [Amortized Analysis](#), [Two Pointers](#), [Sliding Window](#)

---

## Table of Contents

1. [Why This Technique Feels Like Magic](#why-this-technique-feels-like-magic)
2. [Stack Refresher](#stack-refresher)
3. [What Is a Monotonic Stack?](#what-is-a-monotonic-stack)
4. [The Key Observation](#the-key-observation)
5. [Worked Example: Next Greater Element](#worked-example-next-greater-element)
6. [Implementation](#implementation)
7. [Why Is This Actually O(n)?](#why-is-this-actually-on)
8. [Naive vs. Monotonic Stack](#naive-vs-monotonic-stack)
9. [Four Standard Variations](#four-standard-variations)
10. [A Real-World Analogy](#a-real-world-analogy)
11. [Pattern Recognition Checklist](#pattern-recognition-checklist)
12. [Applications](#applications)
13. [The Core Template](#the-core-template)
14. [The Deeper Idea](#the-deeper-idea)
15. [Practice Problems](#practice-problems)
16. [Related](#related)

---

## Why This Technique Feels Like Magic

Some competitive programming techniques are memorable because they are complicated. The **Monotonic Stack** is memorable for the opposite reason — it is almost embarrassingly simple, yet it turns an apparent O(n²) problem into O(n).

At first glance it looks like an ordinary stack: we push things, we pop things. But there is one extra rule:

> **The elements inside the stack are always kept in a particular order — either increasing or decreasing.**

That single restriction is enough to unlock a whole family of O(n) algorithms.

---

## Stack Refresher

A stack follows **LIFO — Last In, First Out**.

```cpp
push(2);
push(5);
push(7);
```

```
Top
 ↓
[7]
[5]
[2]
```

Calling `pop()` removes `7`, leaving `[5, 2]`. A stack is the right tool whenever we care about things waiting to be processed in a specific order — and a *monotonic* stack pushes that idea one step further.

---

## What Is a Monotonic Stack?

A **monotonic stack** is a stack whose elements are always increasing, or always decreasing.

```
Increasing: [1, 3, 5, 8]
Decreasing: [9, 7, 4, 2]
```

When a new element arrives that would break the order, we pop elements until the order is restored, *then* push.

```mermaid
flowchart LR
    A["Stack (increasing): 1, 3, 5, 8"] -->|"new value = 4"| B{"8 > 4?"}
    B -->|yes, pop 8| C{"5 > 4?"}
    C -->|yes, pop 5| D["Stack: 1, 3"]
    D -->|push 4| E["Stack: 1, 3, 4"]
```

The elements we throw away aren't lost information — they're elements whose question has just been answered.

---

## The Key Observation

Consider the array:

```
2 1 5 6 2 3
```

We want, for every element, **the first greater element to its right**:

```
2 → 5     1 → 5     5 → 6     6 → none     2 → 3     3 → none
```

The brute-force approach scans right from every index — O(n²), far too slow for n up to 2×10⁵.

The trick: process left to right and keep a stack of elements that are **still waiting** for a greater element.

```mermaid
flowchart LR
    S["Stack: 2, 1  (both waiting)"] -->|"5 arrives"| P1["5 > 1 → answer(1) = 5, pop 1"]
    P1 -->|"5 > 2"| P2["answer(2) = 5, pop 2"]
    P2 --> F["Stack: 5"]
```

> [!NOTE]
> **Mental model:** the stack holds only elements that *might still matter*. The moment an element's question is answered, it is discarded — it can never be useful again.

---

## Worked Example: Next Greater Element

Array: `a = [2, 1, 5, 6, 2, 3]` (indices `0..5`). We store **indices**, not values — indices let us later compute distances (`i - st.top()`), which matters in harder variants.

| Step | Current | Stack before | Action | Stack after | Answers resolved |
|---|---|---|---|---|---|
| 1 | `a[0]=2` | `[]` | push 0 | `[0]` | — |
| 2 | `a[1]=1` | `[0]` | `1 < 2`, push 1 | `[0, 1]` | — |
| 3 | `a[2]=5` | `[0, 1]` | `5>1` pop 1; `5>2` pop 0; push 2 | `[2]` | `ans[1]=5`, `ans[0]=5` |
| 4 | `a[3]=6` | `[2]` | `6>5` pop 2; push 3 | `[3]` | `ans[2]=6` |
| 5 | `a[4]=2` | `[3]` | `2<6`, push 4 | `[3, 4]` | — |
| 6 | `a[5]=3` | `[3, 4]` | `3>2` pop 4; `3<6` stop; push 5 | `[3, 5]` | `ans[4]=3` |

Elements left on the stack (`3, 5`) have no greater element to their right, so they keep the default `-1`.

**Final answer:** `[5, 5, 6, -1, 3, -1]`

---

## Implementation

```cpp
vector<int> nextGreater(vector<int>& a) {
    int n = a.size();
    vector<int> ans(n, -1);
    stack<int> st;

    for (int i = 0; i < n; i++) {
        while (!st.empty() && a[st.top()] < a[i]) {
            ans[st.top()] = a[i];
            st.pop();
        }
        st.push(i);
    }
    return ans;
}
```

---

## Why Is This Actually O(n)?

The code has a `while` loop nested inside a `for` loop, which looks like O(n²) at first glance.

> [!TIP]
> **Amortized analysis:** every element is pushed onto the stack **exactly once** and popped **at most once**. Across the whole run there are at most `n` pushes and `n` pops, so total stack operations are `O(n)` — regardless of how the `while` loop's cost is distributed across iterations.

```
Time:  O(n)
Space: O(n)
```

This is the standard example used to teach amortized analysis in competitive programming.

---

## Naive vs. Monotonic Stack

```cpp
// ❌ Naive: O(n²) — scans right for every index
vector<int> nextGreaterNaive(vector<int>& a) {
    int n = a.size();
    vector<int> ans(n, -1);
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (a[j] > a[i]) {
                ans[i] = a[j];
                break;
            }
        }
    }
    return ans;
}
```

```cpp
// ✅ Monotonic stack: O(n) — each element pushed/popped once
vector<int> nextGreaterStack(vector<int>& a) {
    int n = a.size();
    vector<int> ans(n, -1);
    stack<int> st;
    for (int i = 0; i < n; i++) {
        while (!st.empty() && a[st.top()] < a[i]) {
            ans[st.top()] = a[i];
            st.pop();
        }
        st.push(i);
    }
    return ans;
}
```

---

## Four Standard Variations

| Variation | What it finds | Pop condition |
|---|---|---|
| **Next Greater Element** | first greater element to the right | `a[st.top()] < a[i]` |
| **Next Smaller Element** | first smaller element to the right | `a[st.top()] > a[i]` |
| **Previous Greater Element** | first greater element to the left | same idea, stack represents left-side candidates |
| **Previous Smaller Element** | first smaller element to the left | comparison reversed |

Once the pattern clicks, all four are the same template with the comparison operator (and sometimes the scan direction) swapped.

---

## A Real-World Analogy

Picture people standing in line, each waiting for someone taller to show up:

```
Alice (2)  Bob (1)  ...then Charlie (5) arrives
```

Charlie is taller than both Alice and Bob, so both of their waits are over — there's no reason to keep them in line any longer. The stack keeps only the people who **might still matter in the future**; everyone else is dismissed the instant a taller person arrives.

---

## Pattern Recognition Checklist

> [!TIP]
> Reach for a monotonic stack when a problem says:
>
> *"For each element, find the first element to the right (or left) that is **greater / smaller / taller / shorter**..."*
>
> and the obvious solution is a nested scan — an O(n²) red flag.

Ask yourself:

1. Am I looking for a *next/previous, greater/smaller* relationship?
2. Would the naive approach repeatedly re-scan elements?
3. Can I prove some elements become permanently useless once a better one appears?

If the answer to all three is yes, try a monotonic stack.

```mermaid
flowchart TD
    Q["Is something waiting for a greater/smaller element?"] --> S["Use a Monotonic Stack"]
```

---

## Applications

### Largest Rectangle in a Histogram

Given bar heights `2 1 5 6 2 3`, find the largest rectangle that fits under the skyline:

![77. Bargraph](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/77.%20Bargraph.png)

The answer is `10` (height `5` × width `2`). The hard part — for each bar, how far it can extend left and right while remaining the minimum height in that range — is exactly what a monotonic stack computes in `O(n)`: for each bar, the nearest smaller bar on each side bounds its rectangle.

### Daily Temperatures

Given temperatures `73 74 75 71 69 72 76 73`, find how many days until a warmer day:

```
1 1 4 2 1 1 0 0
```

Same shape as Next Greater Element, just returning the **distance** (`i - st.top()`) instead of the value — which is exactly why indices, not values, belong on the stack.

---

## The Core Template

```cpp
stack<int> st;

for (int i = 0; i < n; i++) {
    while (!st.empty() && a[st.top()] < a[i]) {
        int j = st.top();
        st.pop();
        // a[i] is the answer for j
    }
    st.push(i);
}
```

The entire technique lives in these few lines. The craft is deciding:

- what the stack represents,
- what order it must maintain,
- when to pop,
- what the current element means for whatever just got popped.

---

## The Deeper Idea

A monotonic stack isn't really about stacks — it's about **discarding information intelligently**.

Instead of repeatedly asking *"could this old element still matter?"*, the stack is maintained so that everything inside it is still potentially useful, and anything that can no longer help is removed the instant that becomes provable.

> [!NOTE]
> **The biggest speedups often don't come from doing the same work faster — they come from realizing which work never needs to be done at all.**

Once this clicks, phrases like *"next greater," "next smaller," "previous greater,"* and *"largest rectangle"* should all trigger the same reflex: **monotonic stack**.

---

## Practice Problems

| Problem | Pattern | Difficulty | Link |
|---|---|---|---|
| Next Greater Element I | Next Greater | Easy | TBD |
| Next Greater Element II (circular array) | Next Greater, circular | Medium | TBD |
| Daily Temperatures | Next Greater, distance | Medium | TBD |
| Largest Rectangle in Histogram | Previous/Next Smaller | Hard | TBD |
| Sum of Subarray Minimums | Previous/Next Smaller | Medium | TBD |
| Trapping Rain Water (stack solution) | Monotonic stack variant | Hard | TBD |

---

## Related

* Amortized Analysis
* Two Pointers
* Sliding Window Maximum (deque variant)
* Largest Rectangle in Histogram — Upsolve
