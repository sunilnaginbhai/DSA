# Data structures and algorithms

My C++ solutions and implementation exercises, with a small set of JavaScript problems. The links below open the source files directly.

## Suggested starting points

| Topic | Example |
| --- | --- |
| Tree traversal | [Level order](./102-binary-tree-level-order-traversal/binary-tree-level-order-traversal.cpp) |
| Grid search | [Rotting oranges](./1036-rotting-oranges/rotting-oranges.cpp) |
| Running sums | [Subarray sum equals K](./560-subarray-sum-equals-k/subarray-sum-equals-k.cpp) |
| Sorting | [Merge sort](./DSAqutions/SortingAlgorithms/MergeSort.cpp) |

## Five implementation notes

| Problem | Key idea in this solution | Time | Edge case |
| --- | --- | --- | --- |
| Level order | Capture the queue size before reading each level. | O(n) | An empty tree gives an empty list. |
| Rotting oranges | Start BFS at every rotten orange. Compare the number reached with the initial fresh count. | O(rows × columns) | An isolated fresh orange makes the answer −1. |
| Subarray sum equals K | Fix the left endpoint and extend the right endpoint while maintaining the sum. | O(n²) | Negative numbers can bring the sum back to K. |
| Merge sort | Recursively sort both halves and merge them through a temporary buffer. | O(n log n) | On equal keys, take the left element first. |
| [Contains duplicate](./217-contains-duplicate/contains-duplicate.cpp) | Sort in place and compare neighbors. | O(n log n) | A single value has no duplicate. |

For **Subarray sum equals K**, a faster approach counts earlier prefix sums equal to the running total minus K. Initialize the count of zero to one to include subarrays beginning at index zero. A hash map gives expected O(n) time with O(n) extra space.

## Source index

### Binary trees

- [All nodes distance k in binary tree](./893-all-nodes-distance-k-in-binary-tree/all-nodes-distance-k-in-binary-tree.cpp)
- [Balanced binary tree](./110-balanced-binary-tree/balanced-binary-tree.cpp)
- [Binary tree level order traversal](./102-binary-tree-level-order-traversal/binary-tree-level-order-traversal.cpp)
- [Binary tree maximum path sum](./124-binary-tree-maximum-path-sum/binary-tree-maximum-path-sum.cpp)
- [Binary tree paths](./257-binary-tree-paths/binary-tree-paths.cpp)
- [Binary tree preorder traversal](./144-binary-tree-preorder-traversal/binary-tree-preorder-traversal.cpp)
- [Binary tree right side view](./199-binary-tree-right-side-view/binary-tree-right-side-view.cpp)
- [Binary tree tilt](./563-binary-tree-tilt/binary-tree-tilt.cpp)
- [Binary tree zigzag level order traversal](./103-binary-tree-zigzag-level-order-traversal/binary-tree-zigzag-level-order-traversal.cpp)
- [Check completeness of a binary tree](./998-check-completeness-of-a-binary-tree/check-completeness-of-a-binary-tree.cpp)
- [Count complete tree nodes](./222-count-complete-tree-nodes/count-complete-tree-nodes.cpp)
- [Diameter of binary tree](./543-diameter-of-binary-tree/diameter-of-binary-tree.cpp)
- [Find mode in binary search tree](./501-find-mode-in-binary-search-tree/find-mode-in-binary-search-tree.cpp)
- [Invert binary tree](./226-invert-binary-tree/invert-binary-tree.cpp)
- [Leaf similar trees](./904-leaf-similar-trees/leaf-similar-trees.cpp)
- [Lowest common ancestor of a binary tree](./236-lowest-common-ancestor-of-a-binary-tree/lowest-common-ancestor-of-a-binary-tree.cpp)
- [Maximum depth of binary tree](./104-maximum-depth-of-binary-tree/maximum-depth-of-binary-tree.cpp)
- [Maximum width of binary tree](./662-maximum-width-of-binary-tree/maximum-width-of-binary-tree.cpp)
- [Minimum depth of binary tree](./111-minimum-depth-of-binary-tree/minimum-depth-of-binary-tree.cpp)
- [Path sum](./112-path-sum/path-sum.cpp)
- [Same tree](./100-same-tree/same-tree.cpp)
- [Search in a binary search tree](./783-search-in-a-binary-search-tree/search-in-a-binary-search-tree.cpp)
- [Sum of left leaves](./404-sum-of-left-leaves/sum-of-left-leaves.cpp)
- [Symmetric tree](./101-symmetric-tree/symmetric-tree.cpp)

### Graphs and grids

- [01 matrix](./542-01-matrix/01-matrix.cpp)
- [Cheapest flights within k stops](./803-cheapest-flights-within-k-stops/cheapest-flights-within-k-stops.cpp)
- [Find center of star graph](./1916-find-center-of-star-graph/find-center-of-star-graph.cpp)
- [Find the degree of each vertex](./4271-find-the-degree-of-each-vertex/find-the-degree-of-each-vertex.cpp)
- [Find the town judge](./1039-find-the-town-judge/find-the-town-judge.cpp)
- [Flood fill](./733-flood-fill/flood-fill.cpp)
- [Is graph bipartite](./801-is-graph-bipartite/is-graph-bipartite.cpp)
- [Number of enclaves](./1073-number-of-enclaves/number-of-enclaves.cpp)
- [Number of islands](./200-number-of-islands/number-of-islands.cpp)
- [Rotting oranges](./1036-rotting-oranges/rotting-oranges.cpp)
- [Shortest path in binary matrix](./1171-shortest-path-in-binary-matrix/shortest-path-in-binary-matrix.cpp)

### Arrays and strings

- [3Sum](./15-3sum/3sum.cpp)
- [Array easy](./DSAqutions/Array/Array-easy.cpp)
- [Array partition](./561-array-partition/array-partition.cpp)
- [Assign cookies](./455-assign-cookies/assign-cookies.cpp)
- [Backspace string compare](./874-backspace-string-compare/backspace-string-compare.cpp)
- [Best time to buy and sell stock](./121-best-time-to-buy-and-sell-stock/best-time-to-buy-and-sell-stock.cpp)
- [Calculate digit sum of a string](./2361-calculate-digit-sum-of-a-string/calculate-digit-sum-of-a-string.cpp)
- [Cinema seat allocation](./1487-cinema-seat-allocation/cinema-seat-allocation.cpp)
- [Combination sum](./39-combination-sum/combination-sum.cpp)
- [Contains duplicate](./217-contains-duplicate/contains-duplicate.cpp)
- [Difference between peaks and valleys](./4436-difference-between-peaks-and-valleys/difference-between-peaks-and-valleys.cpp)
- [Distribute elements into two arrays i](./3347-distribute-elements-into-two-arrays-i/distribute-elements-into-two-arrays-i.cpp)
- [Find the distance value between two arrays](./1486-find-the-distance-value-between-two-arrays/find-the-distance-value-between-two-arrays.cpp)
- [Find the largest almost missing integer](./3705-find-the-largest-almost-missing-integer/find-the-largest-almost-missing-integer.cpp)
- [Find the lexicographically smallest valid sequence](./3584-find-the-lexicographically-smallest-valid-sequence/find-the-lexicographically-smallest-valid-sequence.cpp)
- [Generate all substrings](./DSAqutions/STACK-prefix-infix-postfix-IMP/GenaterAlltheSubstring.cpp)
- [Jump game ii](./45-jump-game-ii/jump-game-ii.cpp)
- [Jump game](./55-jump-game/jump-game.cpp)
- [Lemonade change](./890-lemonade-change/lemonade-change.cpp)
- [Length of longest subarray with at most k frequency](./3225-length-of-longest-subarray-with-at-most-k-frequency/length-of-longest-subarray-with-at-most-k-frequency.cpp)
- [Lexicographically smallest palindromic permutation greater than target](./4037-lexicographically-smallest-palindromic-permutation-greater-than-target/lexicographically-smallest-palindromic-permutation-greater-than-target.cpp)
- [Longest common prefix](./14-longest-common-prefix/longest-common-prefix.cpp)
- [Longest palindrome](./409-longest-palindrome/longest-palindrome.cpp)
- [Longest strictly increasing or strictly decreasing subarray](./3372-longest-strictly-increasing-or-strictly-decreasing-subarray/longest-strictly-increasing-or-strictly-decreasing-subarray.cpp)
- [Longest substring of one repeating character](./2319-longest-substring-of-one-repeating-character/longest-substring-of-one-repeating-character.cpp)
- [Make lexicographically smallest array by swapping elements](./3219-make-lexicographically-smallest-array-by-swapping-elements/make-lexicographically-smallest-array-by-swapping-elements.cpp)
- [Maximum length substring with two occurrences](./3349-maximum-length-substring-with-two-occurrences/maximum-length-substring-with-two-occurrences.cpp)
- [Minimum moves to equal array elements iii](./4116-minimum-moves-to-equal-array-elements-iii/minimum-moves-to-equal-array-elements-iii.cpp)
- [Minimum number of changes to make binary string beautiful](./3174-minimum-number-of-changes-to-make-binary-string-beautiful/minimum-number-of-changes-to-make-binary-string-beautiful.cpp)
- [Minimum score by changing two elements](./2706-minimum-score-by-changing-two-elements/minimum-score-by-changing-two-elements.cpp)
- [Move zeroes](./283-move-zeroes/move-zeroes.cpp)
- [Next greater element i](./496-next-greater-element-i/next-greater-element-i.cpp)
- [Remove duplicates from sorted array](./26-remove-duplicates-from-sorted-array/remove-duplicates-from-sorted-array.cpp)
- [Removing minimum and maximum from array](./2212-removing-minimum-and-maximum-from-array/removing-minimum-and-maximum-from-array.cpp)
- [Smallest missing integer greater than sequential prefix sum](./3236-smallest-missing-integer-greater-than-sequential-prefix-sum/smallest-missing-integer-greater-than-sequential-prefix-sum.cpp)
- [Subarray sum equals k](./560-subarray-sum-equals-k/subarray-sum-equals-k.cpp)

### Dynamic programming and games

- [Climbing stairs](./70-climbing-stairs/climbing-stairs.cpp)
- [Number of sets of k non overlapping line segments](./1725-number-of-sets-of-k-non-overlapping-line-segments/number-of-sets-of-k-non-overlapping-line-segments.cpp)
- [Stone game iv](./1617-stone-game-iv/stone-game-iv.cpp)
- [Stone game v](./1685-stone-game-v/stone-game-v.cpp)
- [Stone game viii](./2002-stone-game-viii/stone-game-viii.cpp)
- [Sum game](./2039-sum-game/sum-game.cpp)

### Counting and number problems

- [Check divisibility by digit sum and product](./3918-check-divisibility-by-digit-sum-and-product/check-divisibility-by-digit-sum-and-product.cpp)
- [Kth smallest amount with single denomination combination](./3375-kth-smallest-amount-with-single-denomination-combination/kth-smallest-amount-with-single-denomination-combination.cpp)
- [Longest subsequence with non zero bitwise xor](./4033-longest-subsequence-with-non-zero-bitwise-xor/longest-subsequence-with-non-zero-bitwise-xor.cpp)
- [Smallest divisible digit product i](./3626-smallest-divisible-digit-product-i/smallest-divisible-digit-product-i.cpp)
- [Smallest divisible digit product ii](./3635-smallest-divisible-digit-product-ii/smallest-divisible-digit-product-ii.cpp)

### Stack expressions

- [Infix to postfix](./DSAqutions/STACK-prefix-infix-postfix-IMP/infixTOpostfix.cpp)
- [Infix to prefix](./DSAqutions/STACK-prefix-infix-postfix-IMP/infixTOprefix.cpp)
- [Postfix to infix conversion](./DSAqutions/STACK-prefix-infix-postfix-IMP/Postfix%20to%20Infix%20Conversion.cpp)
- [Postfix to prefix conversion](./DSAqutions/STACK-prefix-infix-postfix-IMP/Postfix%20to%20Prefix%20Conversion.cpp)
- [Prefix to infix conversion](./DSAqutions/STACK-prefix-infix-postfix-IMP/Prefix%20to%20Infix%20Conversion.cpp)
- [Prefix to postfix conversion](./DSAqutions/STACK-prefix-infix-postfix-IMP/Prefix%20to%20Postfix%20Conversion.cpp)

### Sorting and search practice

- [Bubble sort](./DSAqutions/SortingAlgorithms/BubbleSort.cpp)
- [Counting sort](./DSAqutions/SortingAlgorithms/CountingSort.cpp)
- [Insertion sort](./DSAqutions/SortingAlgorithms/InsortionSort.cpp)
- [Merge sort](./DSAqutions/SortingAlgorithms/MergeSort.cpp)
- [Quick sort](./DSAqutions/SortingAlgorithms/QuickSort.cpp)
- [Search in a rotated sorted array](./DSAqutions/SortingAlgorithms/SearchINsortedRotetedARR.cpp)
- [Selection sort](./DSAqutions/SortingAlgorithms/SelectionSort.cpp)

### JavaScript

- [Counter](./2732-counter/counter.js)
- [Function composition](./2741-function-composition/function-composition.js)

