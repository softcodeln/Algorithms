# Algorithms

My implementations of **algorithms** in **C and C++**: searching, sorting, number theory, dynamic programming, graphs and trees, plus solutions to competitive programming problems from **Codeforces**, **HackerRank** and similar sites.

---

## 📂 Repository Structure

```
Algorithms/
├── *.c / *.cpp   # Searching, sorting, number theory, competitive programming
├── DP/           # Dynamic programming, greedy, graphs, trees, bit manipulation
└── GCD-LCM/      # GCD, LCM, modular arithmetic (CLion / CMake project)
```

---

## 🔍 Searching
- [Linear search](linear-search.c)
- [Binary search (C)](binery-search.c), [Binary search (C++)](Binary_searc.cpp)

## 🔃 Sorting
| Algorithm | Files | Average time |
|-----------|-------|--------------|
| Bubble sort | [bubble-sort.c](bubble-sort.c) | O(n²) |
| Selection sort | [selection-sort.c](selection-sort.c) | O(n²) |
| Insertion sort | [insertion-sort.c](insertion-sort.c), [insertion-sort.cpp](insertion-sort.cpp) | O(n²) |
| Merge sort | [MergeSort.cpp](MergeSort.cpp) | O(n log n) |
| Quick sort | [quick-sort.c](quick-sort.c) | O(n log n) |
| Heap sort | [maxheapSort.cpp](maxheapSort.cpp), [minheapsort.cpp](minheapsort.cpp) | O(n log n) |
| Sorting intervals with a custom comparator | [sort-query.cpp](sort-query.cpp) | O(n log n) |

---

## 🧠 Dynamic Programming ([`DP/`](DP))

| Problem | File |
|---------|------|
| Fibonacci (memoization) | [fibnci-DP.cpp](DP/fibnci-DP.cpp) |
| Longest increasing subsequence | [long_incr_subseq.cpp](DP/long_incr_subseq.cpp) |
| Maximum-sum bitonic subsequence | [max_sum_bitonic_subs.cpp](DP/max_sum_bitonic_subs.cpp) |
| Maximum-sum subarray of non-negative numbers | [max_sum_subArry.cpp](DP/max_sum_subArry.cpp) |
| Maximum sum with no two adjacent elements | [max_sum_noAdjcnt.cpp](DP/max_sum_noAdjcnt.cpp) |
| Subset sum | [subset_sum.cpp](DP/subset_sum.cpp) |
| Partition into two subsets with equal sums | [subsets_partition.cpp](DP/subsets_partition.cpp) |
| Unique paths in a grid with obstacles | [uniq_path.cpp](DP/uniq_path.cpp) |
| Path with the maximum average in a matrix | [max_avrg_path.cpp](DP/max_avrg_path.cpp) |
| Count n-digit non-decreasing numbers | [n_digit_non_decrsg.cpp](DP/n_digit_non_decrsg.cpp), [n_digit_non_decrsng.cpp](DP/n_digit_non_decrsng.cpp) |
| Count subsequences | [how often a pattern appears as a subsequence](DP/subsequence_counter.cpp), [subsequences of the form aⁱbʲcᵏ](DP/subsequence_abc.cpp) |
| Minimum operations to convert string A into B | [strg_cnvrt_not.cpp](DP/strg_cnvrt_not.cpp) |
| Memoized recursion | [floor_form.cpp](DP/floor_form.cpp) |

## 🤑 Greedy
- [Activity selection](DP/activton_selection.cpp)
- [Fractional knapsack](DP/Knapsack_frctnl.cpp)
- [Huffman coding (STL)](DP/huffman_STL.cpp)
- [Minimum difference pair](DP/min_diff_pair.cpp)

## 🕸️ Graphs
- Representation as an adjacency list: [graph_repersnt_adjList.cpp](DP/graph_repersnt_adjList.cpp), [grph_reprsntn_adj_list.cpp](DP/grph_reprsntn_adj_list.cpp)
- [BFS traversal](DP/BFS_traversal_graph.cpp), [DFS traversal](DP/DFS_travrsl_graph.cpp)
- Shortest paths: [Dijkstra](DP/DIJKSTRA.cpp), [Bellman–Ford](DP/BELL_man_ford.cpp), [Floyd–Warshall](DP/FLOYD_war_directed.cpp)

## 🌳 Trees & Linked Lists
- [Binary tree construction](DP/BT_constion.cpp), [BST construction](DP/BSTree_cnstrn.cpp)
- [Height of a binary tree](DP/height_BTtree.cpp), [Mirror of a binary tree](DP/miror_BT.cpp), [Minimum node in a BST](DP/minNodeBST.cpp.cpp)
- [Delete a linked-list node without the head pointer](DP/delete_node_without_head.cpp)
- [Min-priority queue using a linked list](DP/priority_queue.cpp)

## 🔢 Bits & Arrays
- [Element that occurs once when every other occurs twice (XOR)](DP/once_no.cpp), [Element that occurs once when every other repeats n times](DP/onceIN_nRepeating_no.cpp)
- [Longest consecutive subset after inserting k elements](DP/bits_set.cpp)
- [Spiral traversal of a matrix](DP/spiral_arr.cpp), [Integer square root using sums of odd numbers](DP/square_root.cpp)
- Counting problems: [occurrences of X](DP/occurence_X.cpp), [twins](DP/twin_counter.cpp), [queue position](DP/que_position.cpp)

---

## ➗ Number Theory & Math

**Top level**
- [Sieve of Eratosthenes](sieveEratosthene.cpp), [Primes in a range [m, n)](prime_upto_m2n.cpp)
- [Euclidean algorithm (GCD)](euclied-algo.cpp)
- [Modular exponentiation](modular-expo.cpp), [Modular arithmetic](modularArithmatic-p1.cpp)
- [Trailing zeroes in n!](trailing_zeroes.cpp), [Reverse a number](reverse_num.cpp), [Area of a triangle](area_trigle.cpp), [Median of two arrays](median.cpp)

**[`GCD-LCM/`](GCD-LCM)**
- Euclidean GCD: [with mod](GCD-LCM/Euclidean-By-mod.cpp), [for very large numbers](GCD-LCM/Euclidean-gcdBy-lrge-no.cpp), [of an array](GCD-LCM/gcd-arry.cpp)
- [LCM](GCD-LCM/lcm.cpp), [HCF and LCM](GCD-LCM/hcf-lcm-1.cpp)
- [Count pairs where gcd(A, B) = B](GCD-LCM/gcd%28A%2CB%29%3DB.cpp)
- [GCD of n repeated x times and n repeated y times](GCD-LCM/gcd-n-repeating_x_and_y.cpp)
- [Replace each matrix cell with the larger of its row GCD and column GCD](GCD-LCM/max-gcd-Row-Colmn-replce.cpp)
- [Modular exponentiation](GCD-LCM/mod-expo.cpp), [Fermat's little theorem](GCD-LCM/fermet-little-theorem.cpp)
- Modular multiplicative inverse: [basic](GCD-LCM/mod-multi-invrse.cpp), [fast](GCD-LCM/multiplctve_invrse_fast.cpp)
- [Multiple array rotations](GCD-LCM/multi-rotate-array.cpp), [String permutations](GCD-LCM/string-permutation.cpp), [String permutations by swapping (C)](GCD-LCM/pllindrme-string.c)

## 🧮 Query Algorithms
- [Mo's algorithm](Mo-algorithm.cpp): answering range queries offline

## 🔤 Strings & Palindromes
- [Next palindrome](next_pellindrm.cpp), [Special palindrome](pellindrme_special.cpp)

---

## 🏆 Competitive Programming

| Problem | Platform |
|---------|----------|
| [T-primes (230B)](T-prime-230B%28codeforces%29.cpp) | Codeforces |
| [Dragon](dragon%28codeforces%29.cpp) | Codeforces |
| [Even-Odd](evenODD%28codeforces%29.cpp) | Codeforces |
| [Fox and Snake](foxSnake%28codeforces%29.cpp) | Codeforces |
| [L56 Game](L56GAME%28codeforces%29.cpp) | Codeforces |
| [Math](math%28codeforces%29.cpp) | Codeforces |
| [New Year Candles](NewYearCandle%28codeforces%29.cpp) | Codeforces |
| [Next Round](next%20round%28codeforces%29.c) | Codeforces |
| [Sea Battle](sea_battle%28codeforces%29.cpp) | Codeforces |
| [Sheep Protection](sheep-protection%28codeforces%29.cpp) | Codeforces |
| [String Transformation](string_transfmton%28codeforces%29.cpp) | Codeforces |
| [Weird Subtraction](wiered-substrcton%28codeforces%29.cpp) | Codeforces |
| [Zero-One](zero-one%28codeforces%29.cpp) | Codeforces |
| [Leonardo's Prime Factors](leonardoPrime-hackerrank.cpp) | HackerRank |
| [Connecting Towns](connecting-town.cpp) | HackerRank |
| [Paper Cutting](paper-cutting.cpp) | Competitive programming |

---

## 🚀 Compiling and Running

**Prerequisites:** a C/C++ compiler such as GCC or Clang.

```bash
# C++
g++ -std=c++17 -O2 DP/DIJKSTRA.cpp -o dijkstra && ./dijkstra

# C
gcc quick-sort.c -o quicksort && ./quicksort
```

Most programs read their input from stdin. Many solutions include `<bits/stdc++.h>`, which comes with GCC. On macOS with Clang, compile them with Homebrew's `g++-14` instead.

`GCD-LCM/` is a CLion project with a `CMakeLists.txt`, but each file can also be compiled on its own as shown above.

---

## 🔗 Related

- [DataStructures-Algorithms](https://github.com/softcodeln/DataStructures-Algorithms): data structures (arrays, linked lists, stacks, heaps) and the same top-level algorithms
