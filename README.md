# Longest Valid Parentheses

This repository contains my solution to the "Longest Valid Parentheses" programming problem.

## Language
Java

## Idea

I solved this problem using a stack. The stack stores the indices of opening parentheses. I initialized it with `-1` so that calculating the length of a valid substring becomes easier.

While traversing the string:
- If the current character is `(`, I push its index onto the stack.
- If it is `)`, I pop from the stack.
- If the stack becomes empty after popping, I push the current index as the new base.
- Otherwise, I calculate the current valid substring length using the current index and the top of the stack, and update the maximum length.

## Complexity

- Time Complexity: **O(n)**
- Space Complexity: **O(n)**

## Example

Input:
```
)()())
```

Output:
```
4
```