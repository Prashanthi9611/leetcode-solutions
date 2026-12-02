# Problem: Reverse a String (Easy)

**Link:** https://leetcode.com/problems/reverse-string/

### Approach

I used the two-pointer technique. One pointer starts at the beginning of the character array, and another starts at the end. I swap the characters and move both pointers toward the center until they meet.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

The solution reverses the character array in place without creating another array. I tested a normal string and a single-character edge case locally.