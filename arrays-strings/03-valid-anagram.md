# Valid Anagram

**LeetCode Link:** https://leetcode.com/problems/valid-anagram/

## Approach
First, check whether both strings have the same length. If their lengths are different, they cannot be anagrams.

Then, sort both strings alphabetically. If the sorted strings are equal, they are anagrams.

## Time Complexity
O(n log n) — Sorting both strings takes this time.

## Space Complexity
O(n) — Sorting may require additional space.

## Learning Notes
- Learned to use the `sort()` function in C++.
- Understood how sorting helps compare character frequencies.
- Tested the solution using two test cases.