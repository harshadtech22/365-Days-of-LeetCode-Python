
# Day 2 - Longest Substring Without Repeating Characters

## Problem Details
- **LeetCode Problem:** 3
- **Difficulty:** Medium
- **Language:** Python 3
- **Topics:** String, Sliding Window, Hash Set

## Problem Statement
Given a string `s`, find the length of the longest substring without duplicate characters.

## Examples

**Example 1:**
- Input: `s = "abcabcbb"`
- Output: `3`
- Explanation: The longest substring is `"abc"`.

**Example 2:**
- Input: `s = "bbbbb"`
- Output: `1`
- Explanation: The longest substring is `"b"`.

**Example 3:**
- Input: `s = "pwwkew"`
- Output: `3`
- Explanation: The longest substring is `"wke"`.

## Approach: Sliding Window

Used the Sliding Window technique with a Python Set.

Two pointers are maintained:
- `left`: Starting position of the current window.
- `right`: Ending position of the current window.

A Set stores unique characters in the current window.

When a duplicate character is found:
1. Remove characters from the left side of the window.
2. Move the left pointer forward.
3. Continue until the duplicate character is removed.
4. Add the current character to the Set.
5. Update the maximum substring length.

## Python Solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s):
        seen = set()
        left = 0
        max_length = 0

        for right in range(len(s)):
            while s[right] in seen:
                seen.remove(s[left])
                left += 1

            seen.add(s[right])

            max_length = max(max_length, right - left + 1)

        return max_length
```

## Explanation of the Code

1. `seen = set()` creates an empty Set to store unique characters.
2. `left = 0` initializes the starting position of the window.
3. `max_length = 0` stores the maximum valid substring length.
4. `for right in range(len(s))` traverses the string.
5. `while s[right] in seen` checks whether the current character is repeated.
6. `seen.remove(s[left])` removes the leftmost character from the Set.
7. `left += 1` moves the left pointer forward.
8. `seen.add(s[right])` adds the current character to the Set.
9. `max_length = max(max_length, right - left + 1)` calculates and updates the maximum substring length.
10. `return max_length` returns the final answer.

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(min(n, k))

Where:
- `n` = Length of the input string.
- `k` = Number of possible distinct characters.

## Key Learnings

1. Understanding the Sliding Window technique.
2. Using Python Sets to identify duplicate characters.
3. Understanding the Two Pointer approach.
4. Optimizing string problems using O(n) time complexity.

## LeetCode Problem Link

https://leetcode.com/problems/longest-substring-without-repeating-characters/

---

**Challenge:** 365 Days of LeetCode  
**Day:** 2/365  
**Status:** Completed
