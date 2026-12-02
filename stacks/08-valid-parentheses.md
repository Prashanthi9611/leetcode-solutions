# Valid Parentheses

**LeetCode Link:** https://leetcode.com/problems/valid-parentheses/

## Approach
Use a stack to store opening brackets.

When an opening bracket appears, push it onto the stack.

When a closing bracket appears:
- Check whether the stack is empty.
- Pop the top opening bracket.
- Check whether it matches the closing bracket.

If any brackets do not match, return false.

At the end, return true only if the stack is empty.

## Time Complexity
O(n) — Each character is processed once.

## Space Complexity
O(n) — In the worst case, the stack stores all opening brackets.

## Learning Notes
- Learned how to use a stack for bracket matching.
- Practiced checking matching pairs.
- Tested valid and invalid bracket strings.