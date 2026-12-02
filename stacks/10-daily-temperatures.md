
# 10. Daily Temperatures

- **Problem:** Daily Temperatures
- **LeetCode:** https://leetcode.com/problems/daily-temperatures/
- **Difficulty:** Medium
- **Topic:** Stack
- **Language:** C++

## Problem Description

Given an array of daily temperatures, return an array
where each element represents the number of days to wait
until a warmer temperature.

If there is no future day with a warmer temperature,
the answer is 0.

## Approach

1. Create a result array initialized with 0.
2. Use a stack to store indexes of days.
3. Traverse the temperature array.
4. If the current temperature is warmer than the temperature
   at the top of the stack, pop that index.
5. Calculate the waiting days using current index minus
   the previous index.
6. Store the answer in the result array.
7. Push the current index into the stack.

## Example

Input:

`[73, 74, 75, 71, 69, 72, 76, 73]`

Output:

`[1, 1, 4, 2, 1, 1, 0, 0]`

## Complexity

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Result

- LeetCode Submission: Accepted
- Local Testing: Successful
