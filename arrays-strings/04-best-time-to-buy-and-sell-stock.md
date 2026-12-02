# Best Time to Buy and Sell Stock

**LeetCode Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

## Approach
Track the minimum stock price seen so far.

For each day, calculate the profit by subtracting the minimum price from the current price. Update the maximum profit whenever a larger profit is found.

If prices keep decreasing, return 0 because no profitable transaction is possible.

## Time Complexity
O(n) — The array is traversed once.

## Space Complexity
O(1) — Only a few variables are used.

## Learning Notes
- Learned to find the maximum profit using a single traversal.
- Understood how to track the minimum value.
- Tested the solution using two test cases.