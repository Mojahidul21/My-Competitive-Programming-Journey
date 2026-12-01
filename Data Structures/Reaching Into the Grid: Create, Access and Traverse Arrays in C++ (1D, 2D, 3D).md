![A monkey walks into the grid to reach the banana at v[1][1]](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/53.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Hook.svg)  

# Reaching into the Grid: Create, Access and Traverse Arrays in C++ (1D, 2D, 3D)
> - **Chapter:** Data Structures
> - **Level:** Beginner → Advanced
> - **Language:** C++ (C++11 core, newer features are tagged)
> - **Topic:** Arrays, vectors, grids

A 2D array is not a new kind of thing. It is a **1D array whose elements are 1D arrays**, and a 3D array is a 1D array of 2D arrays. Once that clicks, creating one, reaching into one and walking over one are all the same move repeated.

> 💡 **The one rule:** each `[]`, `.front()` or `.back()` **peels exactly one layer**.

> [!NOTE]
> **What this article covers, and what it does not.**
> There are many ways to create, access and traverse arrays in C++. This article covers the **common ones in depth**, and a **small taste of the less common ones** in Part 7. It is a foundation, not a complete catalogue.
>
> **Not covered here:** raw pointers and pointer arithmetic, `std::mdspan`, `views::cartesian_product`, iterators over nested containers, sparse grids stored in a `map`, `bitset` grids, and **BFS / DFS on grids**. Grid BFS and DFS are a graph topic. Here, "traversal" means walking over cells with loops: rows, columns, diagonals, spirals.

**Quick path:**  
Only need to build a grid? Go to Part 2.  
Stuck on `v.back().back()`? Part 3.  
Need to loop over a grid? Part 4.  
Want `accumulate`, `sort`, `max_element`? Part 5.  
Want contest examples? Part 6.

## Table of Contents

- [Part 1. The Big Idea: Peeling Layers](#part-1-the-big-idea-peeling-layers)
  - [Where do arrays live in real life?](#where-do-arrays-live-in-real-life)
- [Part 2. Build: Creating and Initializing](#part-2-build-creating-and-initializing)
  - [2.1 Pick a container](#21-pick-a-container)
  - [2.2 One dimension](#22-one-dimension)
  - [2.3 Two dimensions](#23-two-dimensions)
  - [2.4 Three dimensions](#24-three-dimensions)
  - [2.5 Assigning and filling values](#25-assigning-and-filling-values)
  - [2.6 Reading input and printing](#26-reading-input-and-printing)
  - [2.7 Passing a grid to a function](#27-passing-a-grid-to-a-function)
  - [2.8 Contest rules for building](#28-contest-rules-for-building)
- [Part 3. Access](#part-3-access)
  - [3.1 One dimension](#31-one-dimension)
  - [3.2 Two dimensions](#32-two-dimensions)
  - [3.3 Three dimensions](#33-three-dimensions)
  - [3.4 Diagonals](#34-diagonals)
  - [3.5 The flat view: converting between 1D and 2D positions](#35-the-flat-view-converting-between-1d-and-2d-positions)
- [Part 4. Traverse](#part-4-traverse)
  - [4.1 One dimension](#41-one-dimension)
  - [4.2 Two dimensions: row by row (the default) and column by column](#42-two-dimensions-row-by-row-the-default-and-column-by-column)
  - [4.3 Neighbors with direction arrays](#43-neighbors-with-direction-arrays)
  - [4.4 Special patterns](#44-special-patterns)
  - [4.5 Three dimensions](#45-three-dimensions)
  - [4.6 Traversal habits worth keeping](#46-traversal-habits-worth-keeping)
- [Part 5. STL on Arrays](#part-5-stl-on-arrays)
  - [5.1 The everyday algorithms](#51-the-everyday-algorithms)
  - [5.2 The same tools on a 2D grid](#52-the-same-tools-on-a-2d-grid)
  - [5.3 STL gotchas](#53-stl-gotchas)
- [Part 6. Real Life and Competitive Programming](#part-6-real-life-and-competitive-programming)
  - [6.1 Group a sorted list into rows (Codeforces 2292B Grapefruit Juice)](#61-group-a-sorted-list-into-rows-codeforces-2292b-grapefruit-juice)
  - [6.2 2D prefix sums: any rectangle sum in O(1)](#62-2d-prefix-sums-any-rectangle-sum-in-o1)
  - [6.3 A DP table: counting paths](#63-a-dp-table-counting-paths)
  - [6.4 Index mapping classics: transpose and rotate](#64-index-mapping-classics-transpose-and-rotate)
  - [6.5 More places arrays appear](#65-more-places-arrays-appear)
  - [6.6 Contest checklist](#66-contest-checklist)
- [Part 7. Beyond the Common](#part-7-beyond-the-common)
  - [7.1 Counting from the end](#71-counting-from-the-end)
  - [7.2 Sentinel border: delete the bounds check](#72-sentinel-border-delete-the-bounds-check)
  - [7.3 Wrap-around (a donut grid)](#73-wrap-around-a-donut-grid)
  - [7.4 Swap whole rows in O(1)](#74-swap-whole-rows-in-o1)
  - [7.5 Unpack pairs and triples](#75-unpack-pairs-and-triples)
  - [7.6 Get bounds checking for free while debugging](#76-get-bounds-checking-for-free-while-debugging)
- [Part 8. Pitfalls](#part-8-pitfalls)
- [Part 9. Cheat Sheet](#part-9-cheat-sheet)
- [Part 10. Judge Yourself Arena](#part-10-judge-yourself-arena)
- [Part 11. Practice Problems](#part-11-practice-problems)

---

## Part 1. The Big Idea: Peeling Layers

```mermaid
flowchart LR
    A["v : whole 2D grid"] -->|"v.back()"| B["last row : 1D"]
    B -->|".back()"| C["last element : one number"]
    A -->|"v.front()"| D["first row : 1D"]
    D -->|".front()"| E["first element : one number"]
```

Read the type of any container from the **outside in**. For `vector<vector<int>> v`:

- `v` is a vector **of rows**,
- each row is a vector **of numbers**.

So `v[i]` is a whole row, and `v[i][j]` is one number. Every later part of this article is this idea applied again: building peels layers in reverse (you create the outer layer, then fill each inner layer), accessing peels one layer per accessor, and traversing repeats an access many times.

### Where do arrays live in real life?

![Cinema seats, spreadsheet, game tile map and image pixels as arrays](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/54.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Real%20Life.svg)

| Real thing | Dimensions | Typical access |
|---|---|---|
| a row of seats | 1D | `seat[col]` |
| cinema hall, spreadsheet, chessboard | 2D | `seat[row][col]`, `cell[r][c]` |
| game tile map | 2D | `tile[y][x]` |
| image (height × width × colour channel) | 3D | `img[y][x][channel]` |
| video, 3D scan (frames or slices × rows × columns) | 3D | `frame[t][y][x]` |

---

## Part 2. Build: Creating and Initializing

You cannot access or traverse what you built wrongly. Many "access" bugs actually start here.

### 2.1 Pick a container
![53. One, Two and Three Dimensional Array _ Hook_Remastered.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/53.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Hook_Remastered.svg)  

**Note:** Watch the full experience on the YouTube channel [Ace_Azimuth_Aviator](https://www.youtube.com/shorts/dlIFPDPQ8EY), complete with sound effects (SFX) and animation! 

```mermaid
flowchart TD
    S["What are you storing?"] --> Q1{"Size known at compile time and small?"}
    Q1 -->|yes| A1["std::array or a C array"]
    Q1 -->|no| Q2{"More than one dimension?"}
    Q2 -->|no| V1["vector"]
    Q2 -->|yes| Q3{"Grid of characters?"}
    Q3 -->|yes| VS["vector of string"]
    Q3 -->|no| Q4{"All rows equal length and speed matters?"}
    Q4 -->|yes| F1["flat vector with index i*m+j"]
    Q4 -->|no| VV["vector of vector"]
```

| Container | Size fixed? | Knows its own size? | Typical use |
|---|---|---|---|
| `int a[5]` (C array) | yes, at compile time | no | tiny fixed tables, global arrays |
| `array<int,5>` | yes, at compile time | yes (`size()`) | the same, with `front()`, `back()`, `size()` |
| `vector<int>` | no | yes | the default choice, size decided at run time |
| `vector<vector<int>>` | no | yes, per level | 2D grids, jagged rows |
| `vector<string>` | no | yes | grids of characters |
| flat `vector<int>` | no | yes | rectangular grids where speed matters |

> **Rule of thumb for contests:** use `vector` unless you have a reason not to.

### 2.2 One dimension

```cpp
int c1[5] = {1, 2, 3};                 // C array: 1 2 3 0 0 (missing values become 0)
array<int,5> a1 = {1, 2, 3};           // std::array: same idea, knows size() == 5

vector<int> v0(5);                     // 0 0 0 0 0   (n zeros)
vector<int> v1(5, 7);                  // 7 7 7 7 7   (n copies of 7)
vector<int> v2 = {1, 2, 3};            // from a list
vector<int> v3(v2);                    // a copy of v2
```

Changing a vector's size later:

```cpp
vector<int> v;
v.assign(4, 9);        // 9 9 9 9      replace everything with 4 nines
v.resize(6);           // 9 9 9 9 0 0  new elements are 0
v.resize(2);           // 9 9          extra elements are dropped
```

| Call | What it does |
|---|---|
| `v(n)` | `n` elements, all `0` |
| `v(n, x)` | `n` elements, all `x` |
| `v.assign(n, x)` | throw away old content, now `n` copies of `x` |
| `v.resize(n)` | keep what fits, new slots become `0` |
| `v.clear()` | size becomes `0` |

> ⚠️ **Where the array lives decides its starting values.** A **global** `int G[3][4]` starts as all zeros. A **local** `int L[3][4]` starts with garbage. A `vector` is always zero-filled when you give it a size.

### 2.3 Two dimensions

The standard form: **n rows, each a vector of m values**.

```cpp
int n = 3, m = 4;
vector<vector<int>> g(n, vector<int>(m, 0));   // 3 rows, 4 columns, all 0
```

Read it from the inside out: `vector<int>(m, 0)` is one row of `m` zeros, and `g(n, thatRow)` makes `n` copies of it.

![Animation: building a 3 by 4 vector of vectors and assigning v[1][2] = 7](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/55.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Build%20and%20Assign%20a%20Cell.svg)

**The trap: `v(n)` makes the outer vector, but every row is empty.**

![Comparison of v(3), which leaves empty rows, and v(3, vector of 4 ints)](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/56.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20Trap.svg)

```cpp
vector<vector<int>> bad(n);                    // n rows, each of size 0
cout << bad[0].size();                         // 0
// bad[1][2] = 7;                              // ❌ undefined behavior: row 1 has no cells
```

If you do want to build row by row, give each row its size first:

```cpp
vector<vector<int>> g2(n);
for(auto& row : g2) row.assign(m, 5);          // now every row has m cells, all 5
```

**Other ways to create a 2D grid**

```cpp
vector<vector<int>> g3 = {{1, 2, 3}, {4, 5, 6}};    // from a list: 2 rows, 3 columns

vector<vector<int>> jag(3);                         // jagged: rows of different lengths
jag[0] = {1};
jag[1] = {1, 2};
jag[2] = {1, 2, 3};

int cg[3][4] = {{1,2,3,4}, {5,6,7,8}, {9,10,11,12}};   // C array
int zz[3][4] = {};                                      // C array, all zeros
array<array<int,4>,3> ag = {};                          // std::array: 3 rows of 4

vector<int> flat(n * m);                                // flat: cell (i, j) is flat[i*m + j]
```

**A grid of characters** is simply a vector of strings. A string is already a row of characters, so no inner `vector` is needed:

```cpp
vector<string> sg = {"#..", "...", "..#"};
cout << sg[2][2];            // '#'   row 2, column 2
cout << sg.back().back();    // '#'   same cell
sg[1][1] = '*';              // strings are editable cell by cell
```

### 2.4 Three dimensions

```cpp
int L = 2, R = 2, C = 3;                                   // layers, rows, columns

vector<vector<vector<int>>> c(L, vector<vector<int>>(R, vector<int>(C, 0)));   // spelled out

vector c2(L, vector(R, vector<int>(C, 0)));                // C++17: types deduced, same result
```

Read it the same way as 2D: `vector<int>(C, 0)` is a row, `vector(R, row)` is a layer, `vector(L, layer)` is the whole thing.

### 2.5 Assigning and filling values

```cpp
g[1][2] = 7;                                        // one cell

for(auto& row : g)                                  // every cell of a 2D vector
    fill(row.begin(), row.end(), 3);

g[1].assign(m, 8);                                  // replace one whole row

vector<int> io(5);
iota(io.begin(), io.end(), 1);                      // 1 2 3 4 5   counting values
```

> ⚠️ **`memset` is for C arrays and only fills bytes.** `memset(arr, 0, sizeof arr)` gives all zeros and `memset(arr, -1, sizeof arr)` gives all `-1` on `int` arrays. Any other value (like `5`) gives nonsense, because every **byte** becomes 5. Never use `memset` on a `vector<vector<...>>`.

**Copy or reference?** Assigning a vector copies **everything**:

```cpp
auto cp = g;               // full copy
cp[0][0] = 99;             // g is untouched

auto& same = g;            // a second name for the same grid
same[0][0] = 99;           // changes g
```

### 2.6 Reading input and printing

```cpp
int n, m;
cin >> n >> m;
vector<vector<int>> a(n, vector<int>(m));          // build with the right size FIRST
for(auto& row : a)
    for(auto& x : row)
        cin >> x;                                  // then read into the cells
```

A grid of characters arrives as `n` strings, one per row:

```cpp
vector<string> s(n);
for(auto& row : s) cin >> row;                     // each row is one word, e.g. "#.#"
cout << s[1][2];                                   // row 1, column 2
```

Printing a grid:

```cpp
for(int i = 0; i < n; ++i)
    for(int j = 0; j < m; ++j)
        cout << a[i][j] << (j + 1 < m ? ' ' : '\n');   // spaces between, newline at row end
```

### 2.7 Passing a grid to a function

```cpp
long long total(const vector<vector<int>>& g){          // ✅ const reference: no copy
    long long s = 0;
    for(const auto& row : g) s += accumulate(row.begin(), row.end(), 0LL);
    return s;
}
```

❌ `long long total(vector<vector<int>> g)` copies the whole grid on every call. Use `const T&` to read and `T&` to change the caller's grid.

### 2.8 Contest rules for building

**Size the grid by the test case, not by the maximum.**

```cpp
// ❌ builds a 1000 x 1000 grid for EVERY test case: 10^4 tests = 10^10 cell writes
while(t--){
    vector<vector<int>> g(1000, vector<int>(1000));
    ...
}

// ✅ builds only what this test case needs
while(t--){
    int n, m;
    cin >> n >> m;
    vector<vector<int>> g(n, vector<int>(m));
    ...
}
```

Problems often promise "the sum of `n` over all test cases is at most 2·10⁵". That promise is only useful if each test costs about `n`, not about the maximum. If you reuse a **global** array between tests, clear only the part you used.

**How big is too big?** `int` is 4 bytes, `long long` is 8.

| Grid size | `int` | `long long` |
|---|---|---|
| 1000 × 1000 | 4 MB | 8 MB |
| 5000 × 5000 | 100 MB | 200 MB |
| 10⁴ × 10⁴ | 400 MB | 800 MB |

- Many tiny rows in a `vector<vector<int>>` cost more than the numbers alone, because every row is a separate allocation with its own small header. For millions of tiny rows, prefer the flat layout.
- A big **local** C array (for example `int a[2000][2000]`, 16 MB) can overflow the default stack on many systems. Make it global or `static`, or use a `vector`.

---

## Part 3. Access

### 3.1 One dimension

```cpp
vector<int> a = {5, 8, 2, 9, 4};

cout << a[0];             // 5   first, by index
cout << a.front();        // 5   first, by name
cout << a[a.size() - 1];  // 4   last, by index
cout << a.back();         // 4   last, by name
cout << a.at(2);          // 2   like a[2], but throws if out of range
```
```cpp
vector<int> a = {5, 8, 2, 9, 4};

cout << a[10];       // no check: reads some random memory, garbage or a crash
cout << a.at(10);    // checked: stops with an error, "out of range"
```

| Want | Write | Note |
|---|---|---|
| first element | `a.front()` or `a[0]` | |
| last element | `a.back()` | cleaner than `a[a.size()-1]` |
| element at `i` | `a[i]` | no bounds check |
| element at `i`, safely | `a.at(i)` | throws `std::out_of_range` |

> ⚠️ **Empty-container trap.** `front()` and `back()` on an empty vector are undefined behavior. And `a.size() - 1` on an empty vector wraps around to a huge number, because `size()` is unsigned. Check `!a.empty()` first.

### 3.2 Two dimensions

```cpp
vector<vector<int>> v = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

```
          col 0  col 1  col 2
row 0  →    1      2      3
row 1  →    4      5      6
row 2  →    7      8      9
```

| Expression | What it peels | Result |
|---|---|---|
| `v[1][2]` | row 1, then column 2 | `6` |
| `v.front()` | the first **row** | `{1, 2, 3}` |
| `v.back()` | the last **row** | `{7, 8, 9}` |
| `v.front().front()` | first row → its first | `1` (top-left) |
| `v.front().back()` | first row → its last | `3` (top-right) |
| `v.back().front()` | last row → its first | `7` (bottom-left) |
| `v.back().back()` | last row → its last | `9` (bottom-right) |
| `v.back()[1]` | last row → index 1 | `8` |

Read `v.back().back()` left to right as: *"the last row's last element."* Mixing styles is fine, because `v.back()` is just a row and a row accepts `[]`.

#### Walkthrough: peeling `v.back().back()`

![Animated walkthrough of v.back().back()](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/57.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Walkthrough-2d.svg)

#### Rows are easy, columns are not

A whole row is one object, so `v[i]`, `v.front()` and `v.back()` hand it over directly. A **column** is spread across rows, so there is no shortcut. You visit each row:

```cpp
for(int i = 0; i < (int)v.size(); ++i)
    cout << v[i][0] << ' ';       // first column: 1 4 7

for(auto& row : v)
    cout << row.back() << ' ';    // last column: 3 6 9
```

#### Rows may have different lengths

```cpp
vector<vector<int>> j = {{1}, {2, 3}, {4, 5, 6}};
cout << j.back().back();   // 6, last element of the last row
cout << j[1].size();       // 2, so ask each row for its own length
```

`v.back().back()` always means "last element of the last row". It is the bottom-right corner only when every row has the same length.

#### A grid of characters

`vector<string>` follows the same chains:

```cpp
vector<string> sg = {"#..", "...", "..#"};
cout << sg.front().front();   // '#'   top-left
cout << sg.back().back();     // '#'   bottom-right
cout << sg[1].size();         // 3     columns in row 1
```

### 3.3 Three dimensions

```cpp
vector<vector<vector<int>>> c = {
    { {1, 2, 3},  {4, 5, 6}   },   // layer 0
    { {7, 8, 9},  {10, 11, 12} }   // layer 1
};
```

Read the type from the outside in: `c` is a vector of **layers**, a layer is a vector of **rows**, and a row is a vector of **numbers**. Here: 2 layers, each with 2 rows, each with 3 columns.

| Expression | Meaning | Result |
|---|---|---|
| `c[1][0][2]` | layer 1, row 0, col 2 | `9` |
| `c.front().front().front()` | first layer → first row → first | `1` |
| `c.back().back().back()` | last layer → last row → last | `12` |
| `c.back().front()[1]` | last layer → first row → index 1 | `8` |
| `c[1][0].back()` | layer 1 → row 0 → last | `9` |
| `c.front().back().front()` | first layer → last row → first | `4` |

Same rule as before: **one peel per accessor**. The 3D case simply has one more layer to peel.

#### Walkthrough: peeling `c.back().front()[1]`

![Animated walkthrough of c.back().front()[1]](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/58.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Walkthrough-3d.svg)

### 3.4 Diagonals
| Diagonal | Cells | Rule |
|---|---|---|
| main | `v[i][i]` | `i - j` is constant (here `0`) |
| anti | `v[i][n-1-i]` | `i + j` is constant (here `n-1`) |

```cpp
vector<vector<int>> v = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

```
          col 0  col 1  col 2
row 0  →    1      2      3
row 1  →    4      5      6
row 2  →    7      8      9
```

```cpp
int n = v.size();
for(int i = 0; i < n; ++i) cout << v[i][i] << ' ';        // 1 5 9
for(int i = 0; i < n; ++i) cout << v[i][n - 1 - i] << ' ';// 3 5 7
```

Every cell on one diagonal shares the same `i - j`, and every cell on one anti-diagonal shares the same `i + j`. That makes `i - j` and `i + j` ready-made keys for grouping cells.

### 3.5 The flat view: converting between 1D and 2D positions

A rectangular grid with `m` columns can live in one flat vector. Cell `(i, j)` sits at position `i * m + j`, and a position `id` decodes back to `(id / m, id % m)`:

```cpp
int n = 3, m = 4;
vector<int> flat(n * m);
flat[1 * m + 2] = 5;                  // the cell (1, 2)

int id = 7;
cout << id / m << ' ' << id % m;      // 1 3   the row and the column of position 7
```
**Animation:** encoding cell (1,2) to position 6 and decoding position 7 to cell (1,3)  
![59. One, Two and Three Dimensional Array _ Access _ Flat-2d.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/59.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Flat-2d.svg)

For 3D with `R` rows and `C` columns per layer, cell `(i, j, k)` is at `(i * R + j) * C + k`. Check with `L = 2, R = 2, C = 3`: cell `(1, 0, 1)` is at `(1*2 + 0)*3 + 1 = 7`, which is the value `8` in `1..12`.  

**Animation:** cell (1,0,1) of a 2 by 2 by 3 array is at position 7, which holds the value 8  
![60. One, Two and Three Dimensional Array _ Access _ Flat-3d.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/60.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Flat-3d.svg)

---

## Part 4. Traverse

Access picks **one** element. Traversal visits **many**. All samples below use this grid (3 rows, 4 columns):

```cpp
vector<vector<int>> g = {
    { 1,  2,  3,  4},
    { 5,  6,  7,  8},
    { 9, 10, 11, 12}
};
int n = g.size(), m = g[0].size();   // n = 3 rows, m = 4 columns
```

### 4.1 One dimension

```cpp
vector<int> a = {5, 8, 2, 9, 4};

for(int i = 0; i < ssize(a); ++i)      cout << a[i] << ' ';  // 5 8 2 9 4   when you need the index
for(const auto& x : a)                 cout << x << ' ';     // 5 8 2 9 4   when you only need values
for(int i = ssize(a) - 1; i >= 0; --i) cout << a[i] << ' ';  // 4 9 2 8 5   backwards by index
```

| Loop style | Use it when |
|---|---|
| `for(int i = ...)` | you need the position `i` |
| `for(const auto& x : a)` | read-only visit, no copies |
| `for(auto& x : a)` | you want to **change** the elements |
| `for(auto x : a)` | you want a private copy of each (cheap types only) |

> `ssize(a)` is the signed size from C++20. Before C++20, write `(int)a.size()`.

### 4.2 Two dimensions: row by row (the default) and column by column

![Animation: row by row and column by column traversal](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/61.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Traversal.svg)

```cpp
for(int i = 0; i < n; ++i)
    for(int j = 0; j < m; ++j)
        cout << g[i][j] << ' ';          // 1 2 3 4 5 6 7 8 9 10 11 12
```

Rows go in the **outer** loop and columns in the **inner** loop. Each row sits in one block of memory, so this order is the fast one.

The same walk with range-for, and the form that edits the grid:

```cpp
for(const auto& row : g)
    for(int x : row)
        cout << x << ' ';                // read only

for(auto& row : g)
    for(auto& x : row)
        x *= 2;                          // changes the grid in place
```

Column by column: swap the loops.

```cpp
for(int j = 0; j < m; ++j)
    for(int i = 0; i < n; ++i)
        cout << g[i][j] << ' ';          // 1 5 9 2 6 10 3 7 11 4 8 12
```

Slower on huge grids, but the right tool when you need per-column work. Column sums without a separate pass per column:

```cpp
vector<int> colSum(m, 0);
for(const auto& row : g)
    for(int j = 0; j < m; ++j)
        colSum[j] += row[j];             // 15 18 21 24
```

### 4.3 Neighbors with direction arrays

**Animation:** visiting the four neighbors of cell (1,1) with dx and dy offsets, and the bounds check at cell (0,0)  
![62. One, Two and Three Dimensional Array _ Neighbors.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/62.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Neighbors.svg)  

Instead of writing four copies of the same access, loop over offsets. This is how almost every grid problem looks at the cells around a cell:

```cpp
int dx[] = {-1, 0, 1, 0};
int dy[] = { 0, 1, 0,-1};                          // up, right, down, left
int sum = 0;

for(int d = 0; d < 4; ++d){
    int x = 1 + dx[d], y = 1 + dy[d];              // neighbors of cell (1, 1)
    if(0 <= x && x < n && 0 <= y && y < m)         // bounds check
        sum += g[x][y];
}
cout << sum;                                       // 2 + 7 + 10 + 5 = 24
```

> Using these offsets inside BFS or DFS is a separate topic and is not covered here.

### 4.4 Special patterns

![Animation: snake, anti-diagonal and spiral orders](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/63.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Patterns.svg)

**Snake (zigzag by rows):** even rows go left to right, odd rows go right to left.

```cpp
for(int i = 0; i < n; ++i){
    if(i % 2 == 0)
        for(int j = 0; j < m; ++j)      cout << g[i][j] << ' ';
    else
        for(int j = m - 1; j >= 0; --j) cout << g[i][j] << ' ';
}
// 1 2 3 4 8 7 6 5 9 10 11 12
```

**Anti-diagonal sweep:** cells with the same `i + j` form one anti-diagonal. Walk `s = i + j` from `0` to `n + m - 2` and clamp `i`:

```cpp
for(int s = 0; s <= n + m - 2; ++s){
    for(int i = max(0, s - m + 1); i <= min(n - 1, s); ++i)
        cout << g[i][s - i] << ' ';
    cout << "| ";
}
// 1 | 2 5 | 3 6 9 | 4 7 10 | 8 11 | 12 |
```

**Spiral:** keep four shrinking borders: `top`, `bot`, `l`, `r`.

```cpp
int top = 0, bot = n - 1, l = 0, r = m - 1;
while(top <= bot && l <= r){
    for(int j = l; j <= r; ++j)      cout << g[top][j] << ' ';   ++top;   // go right
    for(int i = top; i <= bot; ++i)  cout << g[i][r]   << ' ';   --r;     // go down
    if(top <= bot){
        for(int j = r; j >= l; --j)  cout << g[bot][j] << ' ';   --bot;   // go left
    }
    if(l <= r){
        for(int i = bot; i >= top; --i) cout << g[i][l] << ' ';  ++l;     // go up
    }
}
// 1 2 3 4 8 12 11 10 9 5 6 7
```

The two `if` guards stop the walk from repeating a row or column when the grid is thin.

![64. One, Two and Three Dimensional Array _ Border and Flat.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/64.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Border%20and%20Flat.svg)  
**Border only:**

```cpp
for(int i = 0; i < n; ++i)
    for(int j = 0; j < m; ++j)
        if(i == 0 || i == n - 1 || j == 0 || j == m - 1)
            cout << g[i][j] << ' ';
// 1 2 3 4 5 8 9 10 11 12
```

**One flat loop:** when you only need to visit every cell once, decode the position instead of nesting loops:

```cpp
for(int id = 0; id < n * m; ++id)
    cout << g[id / m][id % m] << ' ';
// 1 2 3 ... 12
```

### 4.5 Three dimensions

```cpp
vector<vector<vector<int>>> c = {
    { {1, 2, 3},  {4, 5, 6}   },
    { {7, 8, 9},  {10, 11, 12} }
};

for(int l = 0; l < ssize(c); ++l)                 // layer
    for(int i = 0; i < ssize(c[l]); ++i)          // row
        for(int j = 0; j < ssize(c[l][i]); ++j)   // column
            cout << c[l][i][j] << ' ';            // 1 2 3 ... 12

for(const auto& layer : c)                        // same walk, range-for
    for(const auto& row : layer)
        for(int x : row)
            cout << x << ' ';
```

### 4.6 Traversal habits worth keeping

- **Outer loop = row, inner loop = column** unless you truly need column order.
- Use `const auto&` to read and `auto&` to write. A plain `auto` copies a whole row at every step, which is slow and, for writing, wrong.
- Take `n` and `m` once, before the loops, instead of calling `size()` in every condition. Use `m = g[0].size()` only for rectangular grids. For jagged grids use `g[i].size()` per row.
- Name the loop variables after their meaning (`i` row, `j` column, `l` layer) so the chain reads like the access expression.

---

## Part 5. STL on Arrays

The STL algorithms work on a **pair of iterators**: where to start and where to stop. For a vector `a`, that pair is `a.begin(), a.end()`. For one row of a grid, it is `row.begin(), row.end()`. Everything below is a variation of that.

### 5.1 The everyday algorithms

```cpp
vector<int> a = {5, 8, 2, 9, 4};
```

| Goal | Code | Result |
|---|---|---|
| sum | `accumulate(a.begin(), a.end(), 0LL)` | `28` |
| largest value | `*max_element(a.begin(), a.end())` | `9` |
| smallest value | `*min_element(a.begin(), a.end())` | `2` |
| index of the largest | `max_element(a.begin(), a.end()) - a.begin()` | `3` |
| sort ascending | `sort(a.begin(), a.end())` | `2 4 5 8 9` |
| sort descending | `sort(a.rbegin(), a.rend())` | `9 8 5 4 2` |
| reverse | `reverse(a.begin(), a.end())` | order flipped |
| count a value | `count(a.begin(), a.end(), 9)` | `1` |
| count by condition | `count_if(a.begin(), a.end(), [](int x){ return x > 4; })` | `3` |
| position of a value | `find(a.begin(), a.end(), 2) - a.begin()` | `2` |
| all / any / none | `all_of`, `any_of`, `none_of` with a lambda | `true` / `false` |
| fill with a value | `fill(a.begin(), a.end(), 0)` | all `0` |
| fill with 1, 2, 3, ... | `iota(a.begin(), a.end(), 1)` | `1 2 3 4 5` |
| running totals | `partial_sum(a.begin(), a.end(), pre.begin())` | `5 13 15 24 28` |
| first position `>= x` in a **sorted** array | `lower_bound(a.begin(), a.end(), x) - a.begin()` | index |
| min / max of a few values | `min({3, 1, 2})`, `max({3, 1, 2})` | `1`, `3` |

A few things to know:

- `max_element` and `min_element` return an **iterator**, so put `*` in front to get the value, and subtract `begin()` to get the index.
- `lower_bound` only works on a **sorted** range.
- The `partial_sum` target (`pre` here) must be a vector of the same size.

### 5.2 The same tools on a 2D grid

A 2D grid is a list of rows, so you apply the 1D tool to **each row** and combine the answers.

```cpp
vector<vector<int>> gg = {{3, 1, 2}, {9, 7, 8}, {4, 6, 5}};

// total of the whole grid
long long sumAll = 0;
for(const auto& row : gg) sumAll += accumulate(row.begin(), row.end(), 0LL);   // 45

// largest value in the whole grid
int best = INT_MIN;
for(const auto& row : gg) best = max(best, *max_element(row.begin(), row.end()));   // 9

// the sum of each row, then which row is the heaviest
vector<long long> rowSum;
for(const auto& row : gg) rowSum.push_back(accumulate(row.begin(), row.end(), 0LL));
int heaviest = max_element(rowSum.begin(), rowSum.end()) - rowSum.begin();     // row 1

// sort every row
for(auto& row : gg) sort(row.begin(), row.end());       // {1,2,3} {7,8,9} {4,5,6}

// sort the rows themselves, by a key (here: biggest last element first)
sort(gg.begin(), gg.end(), [](const vector<int>& x, const vector<int>& y){
    return x.back() > y.back();
});                                                       // {7,8,9} {4,5,6} {1,2,3}

// sort the rows in dictionary order (compares row by row, element by element)
sort(gg.begin(), gg.end());                               // {1,2,3} {4,5,6} {7,8,9}
```

When you need one algorithm over the **whole grid at once**, flatten it first:

```cpp
vector<int> flat;
for(const auto& row : gg)
    flat.insert(flat.end(), row.begin(), row.end());
cout << *min_element(flat.begin(), flat.end());           // smallest value of the grid
```

### 5.3 STL gotchas

> ⚠️ **The start value of `accumulate` sets the result type.**
> ```cpp
> vector<int> big(3, 1000000000);
> accumulate(big.begin(), big.end(), 0);      // ❌ sums as int: 3·10^9 overflows
> accumulate(big.begin(), big.end(), 0LL);    // ✅ sums as long long: 3000000000
> ```
> Use `0LL` whenever the total can pass about 2·10⁹.

- `*max_element(...)` on an **empty** range is undefined behavior. Check the size first.
- A sort comparator must say "strictly before". Use `>` or `<`, never `>=` or `<=`.
- `sort` does not work on `list` or `set`. It needs random access, which `vector`, `array` and C arrays give.

<details>
<summary>🔧 Advanced (C++20): the same algorithms with <code>ranges::</code></summary>

C++20 lets you pass the whole container instead of a begin and end pair:

```cpp
vector<int> a = {5, 8, 2, 9, 4};
ranges::sort(a);                       // 2 4 5 8 9
cout << *ranges::max_element(a);       // 9
```

> Needs a C++20 compiler setting. Check what your judge supports.

</details>

---

## Part 6. Real Life and Competitive Programming

### 6.1 Group a sorted list into rows (Codeforces 2292B Grapefruit Juice) [↗](https://codeforces.com/contest/2292/problem/B)

**The problem in one line:** `n` fruits with taste values; any `k` fruits can be made into one glass of juice worth `p` points, and a fruit eaten fresh gives its own value. Maximize the total.

**The idea:** sort ascending, then cut the list into rows of `k` fruits. The smallest fruits are the cheapest to give up, so each full row is either eaten (its sum) or juiced (`p`), whichever is bigger. A last row with fewer than `k` fruits cannot make a glass, so it is simply eaten.

**AC submission [↗](https://codeforces.com/contest/2292/submission/400376149)**
```cpp
#include<bits/stdc++.h>
using namespace std;

main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin>>t;
    while(t--){
        int n,k;
        long long p;
        cin>>n>>k>>p;

        vector<int>a(n);
        for(auto&x:a)cin>>x;
        sort(a.begin(),a.end());

        int rows{(n+k-1)/k};            // ceil(n/k)
        vector<vector<int>>b(rows,vector<int>(k,0));
        for(int i{};i<n;++i)
            b[i/k][i%k]=a[i];           // cut the sorted list into rows of k

        long long ans{},sum;
        for(int i{};i+1<rows;++i)       // every full row: eat or juice
            sum=accumulate(b[i].begin(),b[i].end(),0ll),ans+=max(sum,p);

        long long last{accumulate(b.back().begin(),b.back().end(),0ll)};
        ans+=(n%k?last:max(last,p));    // a short last row cannot make juice

        cout<<ans<<'\n';
    }
}
```

Where this article shows up in the solution:

- **Build:** a grid sized `rows × k`, zero-filled so a short last row needs no special care when summing.
- **Index mapping:** `i / k` is the row and `i % k` is the column.
- **Access:** `b.back()` is the last row, and `b[i]` is any full row.
- **STL:** `sort` for the order, `accumulate` with `0ll` for each row sum.

### 6.2 2D prefix sums: any rectangle sum in O(1)

Build a table `P` where `P[i][j]` is the sum of everything in the top-left `i × j` block. One pass builds it, then every rectangle sum costs four lookups.

```cpp
vector<vector<int>> A = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
int N = 3;

vector<vector<long long>> P(N + 1, vector<long long>(N + 1, 0));   // one extra row and column of zeros
for(int i = 1; i <= N; ++i)
    for(int j = 1; j <= N; ++j)
        P[i][j] = A[i-1][j-1] + P[i-1][j] + P[i][j-1] - P[i-1][j-1];

auto rect = [&](int r1, int c1, int r2, int c2){            // inclusive corners, 0-based
    return P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1];
};

cout << rect(1, 1, 2, 2) << 'n';    // 28   (5 + 6 + 8 + 9)
cout << rect(0, 0, 2, 2) << 'n';    // 45   whole grid
cout << rect(0, 1, 1, 2) << 'n';    // 16   (2 + 3 + 5 + 6)
```

The extra row and column of zeros is a small cousin of the sentinel border in Part 7: it removes the `i - 1 < 0` edge cases.  
![65. One, Two and Three Dimensional Array _ 2D-Prefix-Sum.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/65.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%202D-Prefix-Sum.svg)

### 6.3 A DP table: counting paths

Count the ways to walk from the top-left to the bottom-right of an `n × m` grid, moving only right or down. Each cell is the sum of the cell above and the cell to its left:

```cpp
int n = 3, m = 4;
vector<vector<long long>> dp(n, vector<long long>(m, 1));   // first row and column: exactly 1 way
for(int i = 1; i < n; ++i)
    for(int j = 1; j < m; ++j)
        dp[i][j] = dp[i-1][j] + dp[i][j-1];

cout << dp.back().back();    // 10
```

`dp[i-1][j]` and `dp[i][j-1]` are plain accesses, and the answer sits at `dp.back().back()`.  
![66. One, Two and Three Dimensional Array _ DP-Paths.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/66.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20DP-Paths.svg)

### 6.4 Index mapping classics: transpose and rotate

```cpp
vector<vector<int>> t = {{1, 2, 3}, {4, 5, 6}};      // 2 rows, 3 columns
int tn = t.size(), tm = t[0].size();

vector<vector<int>> tr(tm, vector<int>(tn));          // transpose: 3 rows, 2 columns
for(int i = 0; i < tn; ++i)
    for(int j = 0; j < tm; ++j)
        tr[j][i] = t[i][j];                           // tr = {1,4} {2,5} {3,6}

vector<vector<int>> rot(tm, vector<int>(tn));         // rotate 90° clockwise
for(int i = 0; i < tn; ++i)
    for(int j = 0; j < tm; ++j)
        rot[j][tn - 1 - i] = t[i][j];                 // rot = {4,1} {5,2} {6,3}
```

Notice that the result grid is built with the **swapped** sizes: `tm` rows and `tn` columns.

![67. One, Two and Three Dimensional Array _ Transpose and Rotate.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/67.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Transpose%20and%20Rotate.svg)

### 6.5 More places arrays appear

- **Adjacency matrix:** `adj[u][v] = 1` means an edge between `u` and `v`. A `V × V` grid of `0` and `1`.
- **Floyd–Warshall:** the classic `dist[i][j]` table, with a 3D `dp[k][i][j]` view of the same idea.
- **Frequency tables:** `cnt[row][value]` for counting inside groups.

### 6.6 Contest checklist

- Build the grid **with its size** before reading into it.
- Size it by the **test case**, not the maximum.
- Use `0LL` in `accumulate` and `long long` in sum tables.
- Rows are the **outer** loop.
- Check `empty()` before `front()` and `back()`.
- Pass big grids by `const&`.

---

## Part 7. Beyond the Common

This part is a **small taste** of less common techniques. They are useful, but you can write a lot of correct code without them.

### 7.1 Counting from the end

`back()` is only the *last* one. For "second from last" and friends, use the reverse iterator or `end()`:

```cpp
vector<vector<int>> v = {{1,2,3},{4,5,6},{7,8,9}};

cout << v.rbegin()[1].back();   // 6, second-to-last row, its last element
cout << v.end()[-2][0];         // 4, second-to-last row, first element
cout << v.back().rbegin()[1];   // 8, second-to-last element of the last row
```

`rbegin()[k]` means "k-th from the end" (`rbegin()[0]` is `back()`), and `end()[-k]` means the same with `k` starting at 1. Both beat writing `v[v.size() - 2]`.

### 7.2 Sentinel border: delete the bounds check

Pad the grid with one extra ring of harmless values and shift the real data by `+1`. Neighbor access then never leaves the array:

```cpp
vector<vector<int>> p(n + 2, vector<int>(n + 2, 0));   // zero border
p[1][1] = 5;                                           // real cell (0, 0)
cout << p[0][0] + p[1][1];                             // the border cell reads 0, no check needed
```

### 7.3 Wrap-around (a donut grid)

When the top connects to the bottom and the left to the right, use modulo. Add `n` before `%` so a `-1` does not stay negative. Here `v` is the 3 × 3 grid with the values `1` to `9`, so `n = 3`:

```cpp
cout << v[(0 - 1 + n) % n][(0 - 1 + n) % n];   // 9, the cell "above-left" of (0, 0)
cout << v[(2 + 1) % n][(2 + 1) % n];           // 1, the cell "below-right" of (2, 2)
```

![68. One, Two and Three Dimensional Array _ Wrap-around.svg](https://github.com/Mojahidul21/My-Competitive-Programming-Journey/blob/main/Supporting%20Images/68.%20One%2C%20Two%20and%20Three%20Dimensional%20Array%20_%20Wrap-around.svg)

### 7.4 Swap whole rows in O(1)

A row is a vector, and swapping two vectors swaps their internals, not their elements:

```cpp
vector<vector<int>> w = v;
swap(w[0], w[2]);          // rows exchanged without copying numbers
```

### 7.5 Unpack pairs and triples

For a list of small tuples, structured bindings (C++17) name the pieces instead of using `.first` and `[0]`:

```cpp
vector<pair<int,int>> pr = {{1, 2}, {3, 4}};
for(auto& [a, b] : pr) cout << a + b << ' ';  // 3 7
```

### 7.6 Get bounds checking for free while debugging

Compile with `-D_GLIBCXX_DEBUG` and every `v[i][j]` is checked at runtime. A wrong index stops the program with an error instead of silently reading garbage. Another useful flag pair is `-fsanitize=address,undefined`. Remove these flags for the final submission.

<details>
<summary>🔧 Advanced (C++20 / C++23): nicer syntax for access and traversal</summary>

**Read a column like a row (C++20)**

```cpp
vector<vector<int>> v = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
auto col = views::transform(v, [&](auto& row){ return row[1]; });
for(int x : col) cout << x << ' ';                // 2 5 8
```

**Flatten the whole grid into one stream (C++20)**

```cpp
vector<vector<int>> v = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
for(int x : v | views::join) cout << x << ' ';    // every element, row by row: 1 2 3 4 5 6 7 8 9 
```

**Walk backwards (C++20)**

```cpp
for(int x : a | views::reverse) cout << x << ' ';
```

**Write `g[i, j]` instead of `g[i][j]` (C++23)**

```cpp
struct Grid{
        int n, m;
        vector<int> d;
        Grid(int n, int m) : n(n), m(m), d(n * m) {}
        int& operator[](int i, int j){ return d[i * m + j]; }
    };

    Grid g(2, 3);
    g[1, 2] = 42;
    cout << g[1, 2];    // 42
```

> ⚠️ Needs a C++20 or C++23 compiler setting. Check what your judge supports.

</details>

---

## Part 8. Pitfalls

❌ **Empty rows after `v(n)`**

```cpp
vector<vector<int>> v(n);
v[0][0] = 1;                          // undefined behavior
```

✅ **Give each row its size**

```cpp
vector<vector<int>> v(n, vector<int>(m));
```

❌ **Copying a row by accident**

```cpp
auto row = g.back();       // COPY of the last row
row[0] = 100;              // changes the copy only
```

✅ **Take a reference**

```cpp
auto& row = g.back();      // the real last row
row[0] = 100;              // changes the grid
```

❌ **Summing with an `int` start**

```cpp
accumulate(a.begin(), a.end(), 0);       // may overflow
```

✅ **Use `0LL`**

```cpp
accumulate(a.begin(), a.end(), 0LL);
```

Other things to remember:

- `v[i][j]` does **not** check bounds. A wrong `j` silently reads garbage. Use `.at()` while debugging.
- `v.back()` on an empty `v` is undefined, and `v.back().back()` also fails if the last row is empty.
- `v.size()` is the **row** count, `v[0].size()` is the **column** count. Mixing them up is the most common 2D bug.
- `i < v.size() - 1` explodes on an empty vector. Use `ssize(v)` (C++20) or cast with `(int)v.size()`.
- `memset` works for `0` and `-1` only, and only on C arrays.

---

## Part 9. Cheat Sheet

| Goal | 1D | 2D | 3D |
|---|---|---|---|
| create (size, all zero) | `vector<int> a(n)` | `vector<vector<int>> v(n, vector<int>(m))` | `vector<vector<vector<int>>> c(L, vector<vector<int>>(R, vector<int>(C)))` |
| first | `a.front()` | `v.front().front()` | `c.front().front().front()` |
| last | `a.back()` | `v.back().back()` | `c.back().back().back()` |
| by index | `a[i]` | `v[i][j]` | `c[i][j][k]` |
| size of each level | `a.size()` | `v.size()`, `v[0].size()` | `c.size()`, `c[0].size()`, `c[0][0].size()` |
| visit all | `for(auto& x : a)` | two nested range-fors | three nested range-fors |
| visit in reverse | `a \| views::reverse` | `for(i = n-1; i >= 0; --i)` rows | same idea per level |
| visit all, one loop | n/a | `g[id/m][id%m]` | `(id/(R*C), id/C%R, id%C)` |
| flat position | `a[i]` | `f[i*m + j]` | `f[(i*R + j)*C + k]` |
| second from last | `a.rbegin()[1]` | `v.rbegin()[1]` (a row) | `c.rbegin()[1]` (a layer) |
| sum | `accumulate(a.begin(), a.end(), 0LL)` | sum each row, add up | same idea per level |
| max / min | `*max_element(...)`, `*min_element(...)` | per row, then combine | same idea per level |
| sort | `sort(a.begin(), a.end())` | sort each row, or sort the rows | same idea per level |

---

## Part 10. Judge Yourself Arena

Cover the answers. Work each one on paper first, then open the answer to judge yourself. Count your points at the end.

**The data**

```cpp
vector<int> a = {5, 8, 2, 9, 4};

vector<vector<int>> g = {
    {1,  2,  3,  4},
    {5,  6,  7,  8},
    {9, 10, 11, 12}
};

vector<vector<int>> j = {{1}, {2, 3}, {4, 5, 6}};

vector<vector<vector<int>>> c = {
    { {1, 2, 3},  {4, 5, 6}   },
    { {7, 8, 9},  {10, 11, 12} }
};

vector<vector<int>> gg = {{3, 1, 2}, {9, 7, 8}, {4, 6, 5}};
```

**Round 1: Build**

1. What does this print?
```cpp
vector<vector<int>> v(3, vector<int>(4, 2));
cout << v.size() << v[0].size() << v[2][3];
```
<details><summary>Show answer</summary>

`342`. Three rows, four columns, and every cell is `2`.
</details>

2. What does this print?
```cpp
vector<int> b(5, 7);
b.resize(7);
cout << b[6] << b.size();
```
<details><summary>Show answer</summary>

`07`. The new slots created by `resize` are `0`, and the size is `7`.
</details>

3. What does `vector<vector<int>> w(2); cout << w[0].size();` print, and what goes wrong in a later `w[1][1] = 5;`?
<details><summary>Show answer</summary>

It prints `0`. The outer vector has 2 rows, but every row is empty, so `w[1][1] = 5;` is undefined behavior.
</details>

**Round 2: One and two dimensions**

4. What does `a.back() + a.front()` give?
<details><summary>Show answer</summary>

`9`. `a.back()` is `4`, `a.front()` is `5`.
</details>

5. What does `g.back().front()` give?
<details><summary>Show answer</summary>

`9`. Last row is `{9, 10, 11, 12}`, its first element is `9` (bottom-left).
</details>

6. What does `g[1].back() - g.front().back()` give?
<details><summary>Show answer</summary>

`4`. `g[1].back()` is `8`, `g.front().back()` is `4`, and `8 - 4 = 4`.
</details>

7. What does `g.back()[g[0][1]]` give?
<details><summary>Show answer</summary>

`11`. First evaluate the inside: `g[0][1]` is `2`. Then `g.back()[2]` is `11`.
</details>

8. What does `j[1].back() + j.back()[0]` give?
<details><summary>Show answer</summary>

`7`. `j[1]` is `{2, 3}`, so `.back()` is `3`. `j.back()` is `{4, 5, 6}`, so `[0]` is `4`. `3 + 4 = 7`.
</details>

9. What does `g.rbegin()[1].back()` give?
<details><summary>Show answer</summary>

`8`. `g.rbegin()[1]` is the second row from the end, `{5, 6, 7, 8}`, and its `.back()` is `8`.
</details>

**Round 3: Three dimensions and the copy trap**

10. What does `c.back().back().front()` give?
<details><summary>Show answer</summary>

`10`. Last layer is `{{7,8,9},{10,11,12}}`, its last row is `{10,11,12}`, and the first element is `10`.
</details>

11. What does `c[0][1][2] + c[1][0][0]` give?
<details><summary>Show answer</summary>

`13`. `c[0][1][2]` is `6` and `c[1][0][0]` is `7`.
</details>

12. What does this print?
```cpp
auto row = g.back();
row[0] = 100;
cout << g.back().front();
```
<details><summary>Show answer</summary>

`9`. `auto row` makes a **copy**, so the grid is untouched. With `auto& row` it would print `100`.
</details>

**Round 4: Traversal**

13. Using the sweep from Part 4.4 on `g`, what does the group with `s = 2` print?
<details><summary>Show answer</summary>

`3 6 9`. The cells with `i + j = 2` are `g[0][2]`, `g[1][1]` and `g[2][0]`.
</details>

14. Using the snake walk from Part 4.4 on `g`, which number comes right after `8`, and why?
<details><summary>Show answer</summary>

`7`. Row 1 is odd, so it is walked right to left: `8 7 6 5`.
</details>

**Round 5: STL**

15. What does `accumulate(a.begin(), a.end(), 0LL)` give?
<details><summary>Show answer</summary>

`28`. `5 + 8 + 2 + 9 + 4`.
</details>

16. What does `max_element(a.begin(), a.end()) - a.begin()` give?
<details><summary>Show answer</summary>

`3`. The largest value `9` sits at index 3. The subtraction turns the iterator into an index.
</details>

17. After `sort(a.rbegin(), a.rend());`, what are `a[0]` and `a[4]`?
<details><summary>Show answer</summary>

`9` and `2`. Sorting the reversed range puts the array in descending order: `9 8 5 4 2`.
</details>

18. After `sort(gg.begin(), gg.end());`, what is `gg[0][0]`?
<details><summary>Show answer</summary>

`3`. Rows are compared in dictionary order: `{3,1,2}` comes before `{4,6,5}` and `{9,7,8}`.
</details>

**Round 6: Spot the bug**

19. This reads an `n × m` grid. What is wrong?
```cpp
vector<vector<int>> v(n);
for(int i = 0; i < n; ++i)
    for(int j = 0; j < m; ++j)
        cin >> v[i][j];
```
<details><summary>Show answer</summary>

The rows are empty, so every `v[i][j]` is out of range (undefined behavior). Fix: `vector<vector<int>> v(n, vector<int>(m));`.
</details>

20. Three values of `1000000000` are summed. What is wrong?
```cpp
vector<int> big(3, 1000000000);
long long s = accumulate(big.begin(), big.end(), 0);
```
<details><summary>Show answer</summary>

The start value `0` is an `int`, so the sum is computed as `int` and overflows **before** it is stored in the `long long`. Fix: use `0LL`. The correct answer is `3000000000`.
</details>

**Scoring**

| Points | Verdict |
|---|---|
| 17 to 20 | 🥇 Grid Master. You read chains in your sleep. |
| 12 to 16 | 🥈 Solid. Re-read the cheat sheet for the ones you missed. |
| 0 to 11 | 🥉 Re-trace Parts 2 and 3 with a pencil, peeling one layer per accessor. |

---

## Part 11. Practice Problems

| Problem | Why it fits |
|---|---|
| [Codeforces 2292B Grapefruit Juice](https://codeforces.com/contest/2292/problem/B) | sorted values cut into rows of `k`; the last row is special (Part 6.1) |
| [Codeforces 263A Beautiful Matrix](https://codeforces.com/problemset/problem/263/A) | find a cell in a 5 × 5 grid and use its coordinates |
| [Codeforces 1772B Matrix Rotation](https://codeforces.com/problemset/problem/1772/B) | a 2 × 2 grid and rotating it, so index mapping |
| [Codeforces 313C Ilya and Matrix](https://codeforces.com/problemset/problem/313/C) | sorting values and grouping them level by level |
| [Codeforces 1783B Matrix of Differences](https://codeforces.com/problemset/problem/1783/B) | the order in which numbers are placed across a grid (snake order, Part 4.4) |

## Related

- Grid BFS and DFS: future article, link TBA.
- C++ Syntax Strategies (`auto&`, range-for, structured bindings): link TBA.

---

*Ace_Azimuth_Aviator*
