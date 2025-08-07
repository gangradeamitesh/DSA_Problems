# DSA_Problems

| #  | Problem Description                                                               | Technique(s) Used                 | Key Logic / Insight                                                                 |
|----|------------------------------------------------------------------------------------|----------------------------------|--------------------------------------------------------------------------------------|
| 1  | Check if one string is an anagram of another                                       | Hashmap (Counter)                | Count characters in both strings and compare frequency dictionaries                 |
| 2  | Group anagrams from a list of strings                                              | Hashmap with sorted keys         | Use sorted string as a key; group original strings by this key                      |
| 3  | Return k most frequent elements from an array                                      | Hashmap + Sorting or Heap        | Count frequencies and pick top `k` elements based on count                          |
| 4  | Longest consecutive sequence in an array (O(n) time)                               | HashSet + Expand from start      | Expand sequence only from numbers that are potential starts (no `num - 1` in set)   |
| 5  | Iterate through 3x3 boxes in Sudoku                                                | Nested loops with steps of 3     | Step through grid by box-row and box-col using range(0, 9, 3)                       |
| 6  | Find all unique triplets in an array that sum to 0                                 | Sorting + Two Pointers           | Fix one element and use two pointers to find two other elements, skip duplicates    |
| 7  | Container With Most Water                                                          | Two Pointers                     | Maximize area by moving the shorter wall inward                                     |
| 8  | Trapping Rain Water                                                                | Two Pointers or Prefix Arrays    | Track left/right max walls and compute trapped water at each bar                    |
| 9  | Maximum profit from a single buy/sell stock                                        | Sliding Window / Two Pointers    | Track min price so far and compute max profit at each step                          |
| 10 | Length of longest substring without repeating characters                           | Sliding Window + Set             | Expand window, shrink when duplicate appears, track max length                      |
| 11 | Count subarrays with sum exactly equal to `k`                                      | Prefix Sum + Hashmap             | Track prefix sums and how often `sum - k` has appeared                              |
| 12 | Longest substring with same letter after at most k replacements                    | Sliding Window + Frequency Dict  | Keep track of most frequent char; shrink window if too many changes needed          |
| 13 | Check if s2 contains a permutation of s1                                           | Sliding Window + Counter         | Track window frequency and compare with s1’s frequency, using incremental update    |
