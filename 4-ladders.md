# Problem ladders

Sorted by the idea you need, not by topic tag. Within a ladder the problems get harder. Ratings are from memory and may be off by a hundred, so check the site.

Rules:

- Run the full [solve loop](2-solve-loop.md) on each. Paper first.
- 30 minutes of honest effort before any hint.
- Assisted solves go into [mistakes.md](mistakes.md) and get redone three days later.
- Move to the next ladder when you solve two in a row alone. You do not need to finish a ladder.

Link format: `https://codeforces.com/problemset/problem/1520/D`.

## A. See the pattern from small cases

The skill behind drill 6. For every one of these, make the table first.

| Problem | Rating | |
| --- | --- | --- |
| 1560B Who's Opposite? | 800 | |
| 1560C Infinity Table | 800 | |
| 1843C Sum in Binary Tree | 800 | |
| 1475B New Year's Number | 900 | |
| 1475A Odd Divisor | 900 | |
| 2008C Longest Good Array | 800 | |
| 1352C K-th Not Divisible by n | 1200 | |
| 1791E Negatives and Positives | 1100 | what can an operation never change? |
| 2009C The Legend of Freya the Frog | 1100 | |

## B. Count instead of search (map, set, count array)

| Problem | Rating | |
| --- | --- | --- |
| 1454B Unique Bid Auction | 800 | |
| 1551B1 Wonderful Coloring - 1 | 800 | |
| 1703D Double Strings | 1100 | set of strings |
| 2000C Numeric String Template | 1000 | two maps |
| 4C Registration System | 1300 | map from name to count |
| 1520D Same Differences | 1200 | move `i` to one side and `j` to the other |
| 1676F Longest Strike | 1300 | |
| 1915E Romantic Glasses | 1300 | prefix sums stored in a set |
| 1475C Ball in Berland | 1400 | count the complement |

## C. Sort, then decide greedily

| Problem | Rating | |
| --- | --- | --- |
| 1353B Two Arrays And Swaps | 800 | |
| 1399B Gifts Fixing | 800 | |
| 1873D 1D Eraser | 800 | |
| 1850D Balanced Round | 900 | |
| 1941B Rudolf and 121 | 1000 | the first element has no choice |
| 1624C Division by Two and Permutation | 1100 | |
| 1343C Alternating Subsequence | 1200 | |
| 1385C Make It Good | 1200 | |
| 1650C Weight of the System of Nested Segments | 1200 | sort pairs, keep indices |
| 1800C2 Powering the Hero (hard version) | 1100 | priority_queue |

## D. Prefix sums, two pointers, binary search

You know the basics. These combine them.

| Problem | Rating | |
| --- | --- | --- |
| 1807D Odd Queries | 900 | |
| 1676E Eating Queries | 1100 | sort, prefix, binary search |
| 1742E Scuza | 1200 | prefix maximum + binary search |
| 1791D Distinct Split | 1000 | prefix and suffix distinct counts |
| 1692E Binary Deque | 1200 | longest window with a fixed sum |
| 1850E Cardboard for Pictures | 1100 | binary search on the answer, watch overflow |
| 1538C Number of Pairs | 1300 | sort + two binary searches |
| 1996C Sort | 1200 | one prefix array per letter |
| 2000D Right Left Wrong | 1200 | |

## E. Small limits mean brute force

Read the constraints and trust them.

| Problem | Rating | |
| --- | --- | --- |
| 1742D Coprime | 1100 | values are at most 1000 |
| 1933C Turtle Fingers: Count the Values of k | 1100 | |
| 1950D Product of Binary Decimals | 1100 | precompute once |
| 1741C Minimize the Thickness | 1100 | try every first segment |
| 1899B 250 Thousand Tons of TNT | 1100 | try every divisor |
| 1926C Vlad and a Sum of Sum of Digits | 1200 | precompute all answers |
| 1490C Sum of Cubes | 1100 | |

## F. Build any valid answer

| Problem | Rating | |
| --- | --- | --- |
| 1454A Special Permutation | 800 | |
| 1343B Balanced Array | 800 | |
| 1497A Meximization | 800 | |
| 1509A Average Height | 800 | |
| 1367B Even Array | 800 | |
| 1611B Team Composition: Programmers and Mathematicians | 800 | |
| 1927C Choose the Different Ones! | 1000 | |
| 1971D Binary Cut | 1100 | |

## G. Number theory and bits

| Problem | Rating | |
| --- | --- | --- |
| 1370A Maximum GCD | 800 | |
| 1474B Different Divisors | 1000 | |
| 1618C Paint the Array | 1100 | gcd of every other element |
| 1933D Turtle Tenacity: Continual Mods | 1200 | |
| 1421A XORwice | 800 | |
| 1527A And Then There Were K | 800 | |
| 1669H Maximal AND | 1300 | decide bit by bit from the top |

## H. Careful implementation

For speed and accuracy. Time yourself.

| Problem | Rating | |
| --- | --- | --- |
| 1941C Rudolf and the Ugly String | 900 | |
| 1915D Unnatural Language Processing | 900 | |
| 1760D Challenging Valleys | 1000 | |
| 1985C Good Prefixes | 1000 | |
| 1857B Maximum Rounding | 1100 | |
| 1619C Wrong Addition | 1200 | |
| 1927D Find the Different Ones! | 1300 | |

## I. Grids and graphs (weeks 5 and 6)

Leave these until A to F feel comfortable. They open up problem E.

| Problem | Rating | |
| --- | --- | --- |
| 1829E The Lakes | 1100 | flood fill on a grid |
| 1676G White-Black Balanced Subtrees | 1300 | DFS on a tree |
| 580C Kefa and Park | 1500 | |
