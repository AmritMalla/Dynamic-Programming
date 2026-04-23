# Dynamic Programming

Welcome to the ultimate resource for learning and practicing Dynamic Programming (DP)! This repository contains resources, practice questions, and coding examples to help you master DP concepts.

## What is Dynamic Programming?

Dynamic Programming is an algorithmic technique for solving an optimization problem by breaking it down into simpler subproblems and utilizing the fact that the optimal solution to the overall problem depends upon the optimal solution to its subproblems.

It mainly relies on two key principles:
1. **Overlapping Subproblems:** The problem can be broken down into subproblems which are reused several times.
2. **Optimal Substructure:** An optimal solution to the problem contains optimal solutions to the subproblems.

### Two Approaches to Dynamic Programming:

1. **Top-Down Approach (Memoization):** This involves solving the problem recursively by breaking it down into subproblems. If the subproblem has already been solved, we return the saved answer. Otherwise, we solve it and save the answer for future use.
2. **Bottom-Up Approach (Tabulation):** This involves solving the problem iteratively by first solving the smaller subproblems and then combining them to solve the larger subproblems. The solutions to the subproblems are stored in a table (like an array or 2D matrix) and are used to build up the solutions to the larger problems.

## Comprehensive Tutorials

Here are some of the best resources available online to learn Dynamic Programming:

* **[MIT 6.006 Introduction to Algorithms - Dynamic Programming](https://www.youtube.com/watch?v=OQ5jsbhAv_M)**: Excellent video lectures explaining the core concepts of DP.
* **[GeeksforGeeks Dynamic Programming Tutorial](https://www.geeksforgeeks.org/dynamic-programming/)**: A comprehensive text-based tutorial covering everything from basic to advanced topics with examples.
* **[FreeCodeCamp - Dynamic Programming - Learn to Solve Algorithmic Problems & Coding Challenges](https://www.youtube.com/watch?v=oBt53YbR9Kk)**: A detailed video course focused on solving typical DP problems.
* **[HackerRank - Dynamic Programming Tutorials](https://www.hackerrank.com/domains/algorithms?filters%5Bsubdomains%5D%5B%5D=dynamic-programming)**: Great explanations and problem-solving strategies.
* **[CP-Algorithms - Dynamic Programming](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)**: Advanced topics and techniques for competitive programming.

## Practice Problems & Platforms

Practicing is the key to mastering Dynamic Programming. Here are some highly recommended platforms and specific problem sets:

### Platforms:

* **[LeetCode - DP Category](https://leetcode.com/tag/dynamic-programming/)**: Hundreds of problems of varying difficulties with community discussions.
* **[AtCoder Educational DP Contest](https://atcoder.jp/contests/dp)**: A carefully curated set of 26 problems ranging from basic to advanced. *Highly recommended for all levels!*
* **[CSES Problem Set - DP](https://cses.fi/problemset/)**: Classic DP problems that are great for building a strong foundation.
* **[Codeforces - DP Tag](https://codeforces.com/problemset?tags=dp)**: Real-world competitive programming problems.
* **[HackerRank - DP Challenges](https://www.hackerrank.com/domains/algorithms/dynamic-programming)**: Good for structured practice.

## Repository Examples

This repository contains implementations of classic Dynamic Programming problems. Check out the [`3. Problems`](./3.%20Problems/) directory for coding examples:

* **[Tower of Hanoi & Binary Tree Inorder Traversal](./3.%20Problems/1.cpp)**
  * Basic examples of recursion: Tower of Hanoi puzzle and binary tree traversals (inorder), along with a recursive bubble sort implementation.
* **[Minimum Cost Path](./3.%20Problems/2.cpp)**
  * Calculates the minimum cost to reach a destination station. Includes exponential recursion, top-down memoization, and bottom-up tabulation (DP) approaches.
* **[Number of Ways to Reach NxN Grid](./3.%20Problems/3.%20NumberOfWaysToReachNxNthGrid.cpp)**
  * Finds the total number of unique paths to reach the bottom-right corner of an NxN grid from the top-left, moving only right or down.
* **[Longest Substring with Equal Half Sum](./3.%20Problems/4.LongestSubstringWithEualHalfSum.cpp)**
  * Finds the length of the longest substring of a numeric string such that the sum of the first half of the substring equals the sum of the second half.
* **[Add Child Sum in Binary Tree](./3.%20Problems/5.addChildSumInBinaryTree.cpp)**
  * Modifies a binary tree such that each node's value is updated to be the sum of its children's values, recursively propagating changes.
* **[Ways to Put Tiles in 2xN Grid](./3.%20Problems/6.waysToPutTilesIn2xNGrid.cpp)**
  * Calculates the number of ways to tile a 2xN board with 2x1 dominoes.
* **[Edit Distance](./3.%20Problems/7.EditDistance.cpp)**
  * Computes the minimum number of operations (insert, delete, replace) required to convert one string into another.
* **[String Interleaving](./3.%20Problems/8.StringInterleaving.cpp)**
  * Determines if a string is formed by the interleaving of two other strings.
* **[0-1 Knapsack Problem](./3.%20Problems/9.0-1Knapsack.cpp)**
  * Classic 0-1 Knapsack problem: maximizes the value of items placed in a knapsack of given capacity.

Happy Coding!
