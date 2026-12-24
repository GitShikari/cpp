# Built-ins by data type

Everything C++ already gives you, grouped by the type you are holding. Look here before writing a loop by hand. If a line exists for it, the loop is wasted contest time.

All of it comes with `#include <bits/stdc++.h>`. Everything works in C++17 unless marked **C++20**. On Codeforces pick a C++20 or newer compiler and you can use all of it.

Cost column: `1` is constant, `log` is logarithmic in the container size, `n` is linear.

Every snippet on this page was compiled and run.

## Which container do I want

| I need to... | Use |
| --- | --- |
| keep a list, index into it, sort it | `vector` |
| know whether a value was seen | `set`, or a `vector<bool>` when values are small |
| count how many times each value appears | `map<T, int>`, or a `vector<int>` when values are small |
| keep values sorted while adding and removing | `set`, or `multiset` when duplicates matter |
| repeatedly take the smallest or the largest | `priority_queue` |
| take the smallest and the largest, or delete a specific value | `multiset` |
| process in arrival order (BFS) | `queue` |
| undo the most recent thing (brackets, nearest greater) | `stack`, or just a `vector` |
| push and pop at both ends | `deque` |
| hold two or three values together | `pair`, `tuple`, `array<int, 3>` |

## Numbers

### Ranges

| Type | Holds up to | Use it for |
| --- | --- | --- |
| `int` | about 2.1 · 10^9 | indices, counts, values up to 10^9 |
| `long long` | about 9.2 · 10^18 | any sum or product of values near 10^9 |
| `double` | 15 significant digits | only when the answer is a real number |
| `char` | one character, really a small integer | letters and digits |
| `bool` | true or false | flags |

`INT_MAX`, `INT_MIN`, `LLONG_MAX` and `LLONG_MIN` are the exact limits. For "infinity" in a minimum search, `1e18` for `long long` and `1e9` for `int` are safer, because you can still add to them without overflow.

### Functions

| Write | Does |
| --- | --- |
| `min(a, b)`, `max(a, b)` | smaller, larger. Both arguments must have the same type |
| `min({a, b, c})`, `max({a, b, c})` | of any number of values |
| `minmax(a, b)` | a pair: `{smaller, larger}` |
| `swap(a, b)` | exchange two variables, of any type |
| `abs(x)` | absolute value |
| `gcd(a, b)`, `lcm(a, b)` | greatest common divisor, least common multiple |
| `sqrtl(x)`, `cbrtl(x)` | square and cube root as `long double`. Correct the result by hand, see below |
| `clamp(x, lo, hi)` | `x` forced into the range `lo..hi` |
| `to_string(x)` | number to string |
| `stoi(s)`, `stoll(s)` | string to `int`, to `long long` |
| `stoll(s, nullptr, 2)` | binary string to number |

### Integer arithmetic

```cpp
a / b                    // rounds toward zero:  7 / 2 == 3,  -7 / 2 == -3
a % b                    // sign follows a:      7 % 3 == 1,  -7 % 3 == -1
((a % m) + m) % m        // remainder that is never negative
(a + b - 1) / b          // a / b rounded up, for positive a and b
1LL * a * b              // multiply as long long. The 1LL must come first
n % 2 == 0               // even
n * (n + 1) / 2          // 1 + 2 + ... + n.   Needs long long past n = 46340

long long r = sqrtl(x);  // exact integer square root:
while (r * r > x) r--;
while ((r + 1) * (r + 1) <= x) r++;
```

Never use `pow` for integers. It returns a `double` and can be off by one after conversion.

### Bits

```cpp
x & y    x | y    x ^ y      // and, or, xor
x << k   x >> k              // multiply by 2^k, divide by 2^k
1LL << k                     // 2^k as long long (k up to 62)
(x >> k) & 1                 // bit k of x: 0 or 1
x | (1 << k)                 // x with bit k switched on
x & ~(1 << k)                // x with bit k switched off
x ^ (1 << k)                 // x with bit k flipped
x & (x - 1)                  // x with its lowest set bit removed
(x & (x - 1)) == 0           // true if x is a power of two (and x > 0)

__builtin_popcount(x)        // how many bits are 1        (int)
__builtin_popcountll(x)      // same, for long long
__builtin_clz(x)             // zero bits at the top       (x must not be 0)
__builtin_ctz(x)             // zero bits at the bottom    (x must not be 0)
31 - __builtin_clz(x)        // position of the highest set bit
63 - __builtin_clzll(x)      // same, for long long
```

Remember `a ^ a == 0` and `a ^ 0 == a`. Many xor problems are only that.

### Characters

A `char` is a number, so arithmetic works on it.

| Write | Does |
| --- | --- |
| `c - '0'` | digit character to its value, 0 to 9 |
| `char('0' + d)` | value 0 to 9 back to a character |
| `c - 'a'` | letter to its index, 0 to 25 |
| `char('a' + i)` | index back to a letter |
| `isdigit(c)`, `isalpha(c)` | is it a digit, is it a letter |
| `islower(c)`, `isupper(c)` | lower case, upper case |
| `tolower(c)`, `toupper(c)` | converted. Returns an `int`, so store it in a `char` |

Your `520A.cpp` compares against 97 and 122 and subtracts 32. `tolower(c) - 'a'` says the same thing readably.

## string

A `string` behaves like a `vector<char>` with extras. Everything in the Algorithms section below also works on it.

| Write | Does | Cost |
| --- | --- | --- |
| `string s(n, 'a')` | n copies of a character | n |
| `cin >> s` | read one word | n |
| `getline(cin, s)` | read a whole line, spaces included | n |
| `s.size()`, `s.empty()` | length, is it empty | 1 |
| `s[i]`, `s.front()`, `s.back()` | character at i, first, last | 1 |
| `s += c`, `s += t`, `s.push_back(c)` | append | 1 per character |
| `s.pop_back()` | remove the last character | 1 |
| `s + t` | a new joined string | n |
| `s.substr(pos, len)` | copy of `len` characters starting at `pos` | len |
| `s.substr(pos)` | copy from `pos` to the end | n |
| `s.find(t)` | index of the first occurrence, or `string::npos` | n · m |
| `s.find(c, from)` | first occurrence at or after `from` | n |
| `s.rfind(t)` | index of the last occurrence | n · m |
| `s.erase(pos, len)` | remove `len` characters at `pos` | n |
| `s.insert(pos, t)` | insert `t` before index `pos` | n |
| `s.replace(pos, len, t)` | replace `len` characters at `pos` by `t` | n |
| `s == t`, `s < t` | compare. `<` is dictionary order | n |
| `s.compare(pos, len, t)` | 0 if that piece of `s` equals `t` | len |
| `s.starts_with(t)`, `s.ends_with(t)` | prefix and suffix test. **C++20** | m |
| `reverse(s.begin(), s.end())` | reverse in place | n |
| `sort(s.begin(), s.end())` | sort the characters | n log n |
| `string(s.rbegin(), s.rend())` | a reversed copy | n |
| `count(s.begin(), s.end(), c)` | how many times `c` appears | n |

```cpp
if (s.find("abc") != string::npos) { /* found */ }

string t(s.rbegin(), s.rend());
bool palindrome = (s == t);

for (char &c : s) c = tolower(c);          // lower-case the whole string

stringstream ss(line);                     // split a line on spaces
string word;
while (ss >> word) { /* use word */ }
```

Traps:

- `s.size()` is unsigned. `s.size() - 1` on an empty string is a huge number, not -1. Write `(int)s.size() - 1`, or store `int n = s.size();` once.
- `s = s + c` copies the whole string every time. `s += c` does not. In a loop that difference is quadratic.
- `s.erase` and `s.insert` in the middle cost n each. Doing them in a loop is the slow part of your `2293A.cpp`.

## vector

| Write | Does | Cost |
| --- | --- | --- |
| `vector<int> a(n)` | n zeros | n |
| `vector<int> a(n, x)` | n copies of x | n |
| `vector<int> a = {1, 2, 3}` | from a list | n |
| `vector<vector<int>> g(n, vector<int>(m, 0))` | n by m grid | n · m |
| `a.size()`, `a.empty()` | length, is it empty | 1 |
| `a[i]`, `a.front()`, `a.back()` | element at i, first, last | 1 |
| `a.push_back(x)` | append | 1 |
| `a.pop_back()` | remove the last | 1 |
| `a.clear()` | remove everything | n |
| `a.resize(n)` | change the length, new slots are 0 | n |
| `a.assign(n, x)` | become n copies of x | n |
| `a.insert(a.begin() + i, x)` | insert before index i | n |
| `a.erase(a.begin() + i)` | remove index i | n |
| `a.erase(a.begin() + l, a.begin() + r)` | remove indices l to r-1 | n |
| `a == b`, `a < b` | compare whole vectors | n |
| `a.begin()`, `a.end()` | start, and one past the last element | 1 |
| `a.rbegin()`, `a.rend()` | the same, walking backwards | 1 |

```cpp
for (int x : a)          { }     // read each element
for (int &x : a)         { }     // modify each element
for (auto &x : a) cin >> x;      // read input

vector<int> b(a.begin() + l, a.begin() + r);     // copy of a[l..r-1]
```

Traps:

- `a.end()` is not an element. `a.erase(a.end())`, which is in your `2283A.cpp`, is undefined. Use `a.pop_back()`.
- `a.erase(a.begin())` shifts everything and costs n. If you keep removing from the front, use a `deque` or move an index.
- `a.back()` and `a.pop_back()` on an empty vector are undefined. Check `a.empty()` first.
- Prefer `vector<int> a(n)` over `int a[n]`.

### 2D

```cpp
vector<vector<int>> g(n, vector<int>(m));
vector<string> grid(n);                       // a grid of characters
for (auto &row : grid) cin >> row;            // grid[i][j] is row i, column j

int dx[] = {1, -1, 0, 0}, dy[] = {0, 0, 1, -1};      // the four neighbours
for (int d = 0; d < 4; d++) {
    int ni = i + dx[d], nj = j + dy[d];
    if (ni < 0 || nj < 0 || ni >= n || nj >= m) continue;
    // grid[ni][nj] is a neighbour of grid[i][j]
}
```

## Algorithms on a range

These take `begin` and `end`. They work on `vector`, `string`, and plain arrays. Below, `ALL` stands for `a.begin(), a.end()`.

### Reorder

| Write | Does | Cost |
| --- | --- | --- |
| `sort(ALL)` | ascending | n log n |
| `sort(a.rbegin(), a.rend())` | descending | n log n |
| `sort(ALL, cmp)` | by your own rule | n log n |
| `stable_sort(ALL, cmp)` | same, equal items keep their order | n log n |
| `reverse(ALL)` | reverse | n |
| `rotate(a.begin(), a.begin() + k, a.end())` | shift left by k, wrapping around | n |
| `unique(ALL)` | squeeze out *adjacent* duplicates, returns the new end | n |
| `next_permutation(ALL)` | step to the next ordering, false after the last one | n |
| `swap(a[i], a[j])` | exchange two elements | 1 |
| `nth_element(a.begin(), a.begin() + k, a.end())` | put the k-th smallest at index k | n |

```cpp
sort(a.begin(), a.end(), [](int x, int y) { return x > y; });    // custom rule

sort(a.begin(), a.end());                              // distinct values, sorted
a.erase(unique(a.begin(), a.end()), a.end());

sort(p.begin(), p.end());                              // every ordering of p
do { /* use p */ } while (next_permutation(p.begin(), p.end()));
```

A comparison rule must return `false` for equal items. Use `<` or `>`, never `<=` or `>=`. With `<=` the sort can crash.

### Ask

| Write | Does | Cost |
| --- | --- | --- |
| `*max_element(ALL)`, `*min_element(ALL)` | the largest, the smallest | n |
| `max_element(ALL) - a.begin()` | index of the largest | n |
| `accumulate(ALL, 0LL)` | the sum. Write `0LL`, or it adds in `int` | n |
| `count(ALL, x)` | how many equal x | n |
| `count_if(ALL, pred)` | how many satisfy a condition | n |
| `find(ALL, x)` | iterator to the first x, or `a.end()` | n |
| `find(ALL, x) - a.begin()` | its index | n |
| `all_of(ALL, pred)`, `any_of(ALL, pred)`, `none_of(ALL, pred)` | does every, some, no element satisfy it | n |
| `is_sorted(ALL)` | is it ascending | n |
| `equal(ALL, b.begin())` | same contents as `b` | n |
| `is_permutation(ALL, b.begin())` | same elements in some order | n^2 worst case |

```cpp
int evens = count_if(a.begin(), a.end(), [](int x) { return x % 2 == 0; });
bool allPositive = all_of(a.begin(), a.end(), [](int x) { return x > 0; });
```

### Fill and build

| Write | Does | Cost |
| --- | --- | --- |
| `fill(ALL, x)` | set every element to x | n |
| `iota(ALL, 0)` | fill with 0, 1, 2, ... | n |
| `partial_sum(ALL, pre.begin())` | running sums into `pre` | n |
| `adjacent_difference(ALL, d.begin())` | differences of neighbours into `d` | n |

Most people write prefix sums by hand, with one extra slot so that ranges are easy:

```cpp
vector<long long> pre(n + 1, 0);
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
long long sum_l_to_r = pre[r + 1] - pre[l];             // a[l] + ... + a[r]
```

### Binary search on a sorted range

The range must be sorted first.

| Write | Does | Cost |
| --- | --- | --- |
| `lower_bound(ALL, x)` | iterator to the first element that is at least x | log |
| `upper_bound(ALL, x)` | iterator to the first element greater than x | log |
| `binary_search(ALL, x)` | is x present | log |
| `equal_range(ALL, x)` | both bounds as a pair | log |

```cpp
int i = lower_bound(a.begin(), a.end(), x) - a.begin();   // also: how many are < x
int j = upper_bound(a.begin(), a.end(), x) - a.begin();   // also: how many are <= x
int copies  = j - i;                                      // how many equal x
int greater_than_x = a.end() - upper_bound(a.begin(), a.end(), x);
int in_range = upper_bound(a.begin(), a.end(), hi) - lower_bound(a.begin(), a.end(), lo);
```

If the result is `a.end()`, no such element exists. Do not dereference it.

## pair and tuple

| Write | Does |
| --- | --- |
| `pair<int, int> p = {x, y}` | make a pair |
| `p.first`, `p.second` | the two parts |
| `auto [x, y] = p` | unpack into two variables |
| `p < q` | compares `first`, then `second` on a tie |
| `vector<pair<int, int>> v` | a list of pairs. `sort` orders by `first`, then `second` |
| `v.push_back({x, y})`, `v.emplace_back(x, y)` | add a pair |
| `tuple<int, int, int> t = {a, b, c}` | three or more values |
| `get<0>(t)` | one part of a tuple |
| `auto [a, b, c] = t` | unpack a tuple |
| `array<int, 3> t = {a, b, c}` | three values of the same type. Sorts and compares like a tuple |

```cpp
vector<pair<int, int>> v(n);                   // sort values, remember where they were
for (int i = 0; i < n; i++) { cin >> v[i].first; v[i].second = i; }
sort(v.begin(), v.end());
for (auto [value, index] : v) { }
```

## set and multiset

Kept sorted at all times. `set` drops duplicates. `multiset` keeps them.

| Write | Does | Cost |
| --- | --- | --- |
| `set<int> s` | empty set | 1 |
| `set<int> s(a.begin(), a.end())` | from a vector | n log n |
| `s.insert(x)` | add | log |
| `s.erase(x)` | remove by value. In a `multiset` this removes **every** copy | log |
| `s.erase(it)` | remove the one element at an iterator | 1 |
| `s.count(x)` | 0 or 1. In a `multiset`, the number of copies | log |
| `s.contains(x)` | is it present. **C++20** | log |
| `s.find(x)` | iterator to x, or `s.end()` | log |
| `s.size()`, `s.empty()`, `s.clear()` | as usual | 1, 1, n |
| `*s.begin()` | the smallest | 1 |
| `*s.rbegin()` | the largest | 1 |
| `s.lower_bound(x)` | iterator to the first element that is at least x | log |
| `s.upper_bound(x)` | iterator to the first element greater than x | log |
| `next(it)`, `prev(it)` | the neighbouring iterator | 1 |
| `for (int x : s)` | visit in increasing order | n |

```cpp
auto it = s.lower_bound(x);                    // smallest element >= x
if (it != s.end()) { int v = *it; }

it = s.upper_bound(x);                         // largest element <= x
if (it != s.begin()) { int v = *prev(it); }

s.erase(s.begin());                            // remove the smallest
s.erase(prev(s.end()));                        // remove the largest

multiset<int> ms;
ms.erase(ms.find(x));                          // remove ONE copy of x (x must be present)
```

Traps:

- Use `s.lower_bound(x)`, the member. `lower_bound(s.begin(), s.end(), x)` gives the same answer but takes linear time on a set.
- A set has no `s[i]`. There is no fast way to get the k-th element.
- `*s.begin()` on an empty set is undefined. So is `prev(s.begin())`.
- `ms.erase(x)` on a multiset removes all copies. This is one of the most common wrong answers at this level.

## map

Keys kept sorted, each with a value.

| Write | Does | Cost |
| --- | --- | --- |
| `map<string, int> m` | empty map | 1 |
| `m[key]` | the value for key. **Creates it as 0 if it was missing** | log |
| `m[key]++`, `m[key] += x` | count or add up | log |
| `m.count(key)` | 1 if present, 0 if not. Does not create | log |
| `m.contains(key)` | same as a bool. **C++20** | log |
| `m.find(key)` | iterator to the entry, or `m.end()` | log |
| `m.at(key)` | the value, and an error if missing | log |
| `m.erase(key)` | remove the entry | log |
| `m.size()` | number of distinct keys | 1 |
| `m.begin()->first`, `m.begin()->second` | smallest key and its value | 1 |
| `m.rbegin()->first`, `m.rbegin()->second` | largest key and its value | 1 |
| `m.lower_bound(key)` | first entry whose key is at least `key` | log |
| `for (auto [key, value] : m)` | visit in increasing key order | n |
| `for (auto &[key, value] : m)` | the same, and `value` can be changed | n |

```cpp
map<int, int> cnt;
for (int x : a) cnt[x]++;                      // frequency of every value
int distinct = cnt.size();

if (--cnt[x] == 0) cnt.erase(x);               // remove one occurrence, drop empty keys

map<int, vector<int>> where;                   // every position of every value
for (int i = 0; i < n; i++) where[a[i]].push_back(i);

map<pair<int, int>, int> seen;                 // a pair as the key
seen[{x, y}]++;
```

Traps:

- `if (m[x] > 0)` inserts `x` when it was missing, so the map grows and `m.size()` changes. To only look, use `m.count(x)`.
- A map with counts that drop to zero still contains those keys. Erase them if you rely on `m.size()` or `m.begin()`.

When the keys are small non-negative integers, a `vector<int> cnt(MAX + 1)` does the same job and is much faster.

## unordered_map and unordered_set

Same methods as `map` and `set`, but not sorted: no `lower_bound`, no smallest or largest, and the visiting order is arbitrary. Operations are constant time on average.

On Codeforces prefer plain `map` and `set`. Tests exist that make the unordered ones slow on purpose, and the `log` of the ordered ones is almost never what causes a time limit. A `pair` cannot be a key of an `unordered_map` without extra code. It works in a `map` directly.

## stack, queue, deque

| Container | Add | Look | Remove |
| --- | --- | --- | --- |
| `stack<int> st` | `st.push(x)` | `st.top()` | `st.pop()` |
| `queue<int> q` | `q.push(x)` | `q.front()`, `q.back()` | `q.pop()` |
| `deque<int> d` | `d.push_back(x)`, `d.push_front(x)` | `d.front()`, `d.back()`, `d[i]` | `d.pop_back()`, `d.pop_front()` |

All of these are constant time, and all have `.size()` and `.empty()`.

`pop()` returns nothing. Read with `top()` or `front()` first, then pop. Calling either on an empty container is undefined, so the loop is always:

```cpp
while (!q.empty()) {
    int x = q.front();
    q.pop();
    // use x, maybe push more
}
```

A `vector` works as a stack with `push_back`, `back` and `pop_back`, and you can still look inside it. A `string` works as a stack of characters the same way.

## priority_queue

Gives you the largest element at any moment. Add and remove cost `log`, looking costs 1.

| Write | Does |
| --- | --- |
| `priority_queue<int> pq` | largest on top |
| `priority_queue<int, vector<int>, greater<int>> pq` | smallest on top |
| `priority_queue<pair<int, int>> pq` | ordered by `first`, then `second` |
| `pq.push(x)` | add |
| `pq.top()` | look at the top |
| `pq.pop()` | remove the top |
| `pq.size()`, `pq.empty()` | as usual |

```cpp
priority_queue<long long, vector<long long>, greater<long long>> pq;   // smallest first
for (long long x : a) pq.push(x);
while (pq.size() > 1) {                        // repeatedly combine the two smallest
    long long x = pq.top(); pq.pop();
    long long y = pq.top(); pq.pop();
    pq.push(x + y);
}
```

You cannot look inside it, iterate it, or remove an arbitrary element. When you need that, use a `multiset`. A quick way to get smallest-first without the long type is to push `-x` and negate when you read.

## bitset

A fixed-size row of bits that is fast to combine. Rare below 1500, so skim it.

| Write | Does |
| --- | --- |
| `bitset<1000> b` | 1000 bits, all 0. The size must be a constant |
| `b[i] = 1`, `b.set(i)`, `b.reset(i)`, `b.flip(i)` | change one bit |
| `b.count()` | how many bits are 1 |
| `b.any()`, `b.none()` | is some bit set, is no bit set |
| `b << k`, `b & c`, `b ^ c` | shift and combine whole bitsets |
| `bitset<8>(x).to_string()` | the binary digits of a number, for debugging |

## Input and output

```cpp
ios::sync_with_stdio(false);          // first two lines of main, always
cin.tie(nullptr);

cin >> n >> s;                        // numbers and words, any whitespace between them
getline(cin, line);                   // a whole line
cin.ignore();                         // skip the leftover newline before a getline that follows cin >>

cout << x << " " << y << "\n";        // "\n", not endl
cout << fixed << setprecision(9) << value << "\n";       // a real number with 9 decimals
cout << (ok ? "YES" : "NO") << "\n";

for (int i = 0; i < n; i++) cout << a[i] << " \n"[i == n - 1];   // space between, newline at the end
```

## Costs at a glance

| Operation | vector | set / map | unordered | priority_queue | deque |
| --- | --- | --- | --- | --- | --- |
| index `[i]` | 1 | no | no | no | 1 |
| add at the end | 1 | log | 1 | log | 1 |
| add at the front | n | log | 1 | no | 1 |
| find a value | n | log | 1 | no | n |
| remove a value | n | log | 1 | top only, log | n |
| smallest / largest | n | 1 | n | 1 for one of them | n |
| next larger than x | log if sorted | log | no | no | log if sorted |
| sorted iteration | after `sort` | always | no | no | after `sort` |
