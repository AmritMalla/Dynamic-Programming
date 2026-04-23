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

* **[Number of Ways To Reach NxNth Grid](./3.%20Problems/3.%20NumberOfWaysToReachNxNthGrid.cpp)**
* **[Longest Substring With Equal Half Sum](./3.%20Problems/4.LongestSubstringWithEualHalfSum.cpp)**
* **[Add Child Sum in Binary Tree](./3.%20Problems/5.addChildSumInBinaryTree.cpp)**
* **[Ways to Put Tiles in 2xN Grid](./3.%20Problems/6.waysToPutTilesIn2xNGrid.cpp)**
* **[Edit Distance](./3.%20Problems/7.EditDistance.cpp)**
* **[String Interleaving](./3.%20Problems/8.StringInterleaving.cpp)**
* **[0-1 Knapsack Problem](./3.%20Problems/9.0-1Knapsack.cpp)**
* ... and more!

Happy Coding!
