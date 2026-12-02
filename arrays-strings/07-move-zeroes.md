# Move Zeroes

**LeetCode Link:** https://leetcode.com/problems/move-zeroes/

## Approach
Use a variable `position` to track where the next non-zero element should be placed.

Traverse the array and move all non-zero elements to the beginning, keeping their original order.

Then fill the remaining positions with zeros.

## Time Complexity
O(n) — The array is traversed a constant number of times.

## Space Complexity
O(1) — The array is modified in place using only a variable.

## Learning Notes
- Learned to move elements in an array in place.
- Practiced preserving the order of non-zero elements.
- Tested the solution using two test cases.