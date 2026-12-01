
CE101 -- LeetCode 121: Best Time to Buy and Sell Stock
Course: CE101 -- Algorithms and Computer Programming I
University: Altınbaş University
Semester: Fall 2026
Student name: Adidi George Alenogena
Student number: 230501720
LeetCode problem: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

A comparison of time and auxiliary-space complexity.

1. Project Overview
This project analyzes and improves a C implementation of LeetCode 121
-- Best Time to Buy and Sell Stock.

The task is to find the maximum possible profit from one stock purchase
and one later sale. The selling day must be after the buying day. If no
profitable transaction is possible, the function returns 0.

The project includes:

An explanation and analysis of the original C program.
Predictions, execution results, and additional test cases.
A trace table showing how the original algorithm finds the maximum
profit.
A time-optimized implementation.
A space-optimized implementation.
A comparison of time and auxiliary-space complexity.

2. Repository Contents
original.c -- The starter program supplied in the assignment, with
the additional test cases used for testing.
optimized_time.c -- A single-pass implementation that reduces the
running time.
optimized_space.c -- An implementation that avoids the extra array
used by the original program.
ADIDI GEORGE 230501720 CE101 ASSIGNMENT -- Written answers to Questions 1--5, including
explanations, test results, complexity analysis, and AI-use
disclosure.
screenshots/ -- Screenshots showing compilation and program
output.

4. Tests
Input	Expected	Notes
[7, 1, 5, 3, 6, 4]	5	Buy at 1, sell at 6
[7, 6, 4, 3, 1]	0	Prices only fall
[5]	0	Edge case: one price.
[3, 11, 2]	8	Buy at 3, sell at 11; the later drop is unusable
All versions give the expected results.

Complexity summary
Version	Time	Auxiliary space
original.c	O(n²)	O(n) (bestForBuy array)
optimized_time.c / optimized_space.c	O(n)	O(1)
Main idea of the optimization: scan the prices once and remember the lowest price seen so far. For each day, the best profit from selling that day is price - lowestSoFar. Keep the largest value.

AI use
I used Claude.ai as a learning aid.

