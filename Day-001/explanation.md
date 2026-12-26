
# Day 1 - Two Sum

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topic:** Array, Hash Map  
**Language:** Python 3

## Problem
Find two different elements in an array
whose sum equals the given target.
Return their indices.

## Approach
Used a Hash Map (Python Dictionary)
to store previously visited numbers
and their indices.

For each element:
1. Calculate the complement.
2. Check whether it exists in the dictionary.
3. If found, return both indices.
4. Otherwise, store the current number.

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Key Learning
Learned how to use Python dictionaries
to optimize array searching problems.

## LeetCode
https://leetcode.com/problems/two-sum/
