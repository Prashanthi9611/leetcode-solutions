# Longest Common Prefix

**LeetCode Link:** https://leetcode.com/problems/longest-common-prefix/

## Approach
Start with the first string as the prefix.

Compare the prefix with each remaining string. If a string does not start with the current prefix, remove the last character from the prefix.

Continue until the prefix matches all strings or becomes empty.

## Time Complexity
O(n × m) — Where n is the number of strings and m is the length of the prefix.

## Space Complexity
O(m) — A prefix string is stored.

## Learning Notes
- Learned how to compare strings using `find()`.
- Understood how to reduce a prefix until it matches.
- Tested the solution using two test cases.