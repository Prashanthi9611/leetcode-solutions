# Problem: Two Sum (Easy)

**Link:** https://leetcode.com/problems/two-sum/

### Approach

I used two nested loops to check every possible pair of elements in the array. If the sum of the two elements equals the target, I return their indices.

### Complexity

- Time: O(n²)
- Space: O(1) auxiliary space

### Notes

The solution checks different elements by starting the second loop at `i + 1`. This avoids using the same element twice. I tested a typical case and a duplicate-number edge case locally before submission.