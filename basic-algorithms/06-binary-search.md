# Binary Search

**LeetCode Link:** https://leetcode.com/problems/binary-search/

## Approach
Binary Search is used on a sorted array.

Set two pointers, `left` and `right`, to the beginning and end of the array.

Find the middle element:
- If it equals the target, return its index.
- If it is smaller than the target, search the right half.
- If it is larger than the target, search the left half.

If the target is not found, return -1.

## Time Complexity
O(log n) — The search space is halved in every iteration.

## Space Complexity
O(1) — Only a few variables are used.

## Learning Notes
- Learned how binary search works on sorted arrays.
- Practiced updating the left and right pointers.
- Tested both found and not-found cases.