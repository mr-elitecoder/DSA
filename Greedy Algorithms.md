# Greedy Algorithms - Summary, Key Concepts & Exam/Interview Prep

## Overview
This lecture covers **Greedy Algorithms** as a strategy for solving optimization problems. Greedy algorithms make the locally optimal choice at each stage with the hope of finding a global optimum. They are iterative, easy to implement, but do **not always** guarantee the optimal solution (though they do for many classic problems).

### Core Idea of Greedy Thinking
- Choose the "best" option available at the moment (local optimum).
- Decisions are made iteratively, reducing the problem size each time.
- No backtracking; once a choice is made, it's final.
- Useful for optimization but requires proving **Greedy Choice Property** (that local optimum leads to global) for correctness.

## Key Greedy Algorithms Covered

### 1. Greedy Activity Selection
- **Problem**: Select maximum number of non-overlapping activities (or maximize resource utilization time).
- **Input**: List of activities with start & finish times.
- **Approach**:
  - Sort activities by **finish time** (ascending).
  - Pick the first activity, then repeatedly pick the next compatible activity (start time ≥ previous finish time).
- **Goal**: Maximize number of activities or total time used.
- **Complexity**: **O(n log n)** due to sorting + O(n) for selection.
- **Example**: Activities sorted by end time; select (8-9), (9-10:15), (11-12:30), etc.

### 2. Greedy Money Counting (Coin Change)
- **Problem**: Return change using minimum number of coins/denominations.
- **Approach**: Always pick the **largest denomination** ≤ remaining amount.
- **Example**: Change = 6688 with denominations {5000,1000,...}.
- **Complexity**: O(m) where m is number of denominations.
- **Note**: Works optimally for canonical coin systems but may fail for arbitrary sets.

### 3. Knapsack Problem (Greedy Variants)
- **0/1 Knapsack**:
  - Items cannot be fractionated.
  - Greedy by **value/weight ratio** is **approximate**, **not optimal**.
  - True optimal needs Dynamic Programming.
- **Fractional Knapsack**:
  - Items **can** be taken in fractions.
  - Greedy by value/weight ratio **is optimal**.

### 4. Frog Jumping
- **Problem**: Reach position `n` from 0 with minimum jumps, max jump length `r`, only on lily pads.
- **Approach**: From current position, always jump to the **farthest** reachable lily pad within range.
- **Goal**: Minimize jumps.
- **Complexity**: Typically O(n).

## Other Classic Greedy Algorithms Mentioned
- Dijkstra’s Algorithm
- Kruskal’s & Prim’s (MST)
- Huffman Encoding

## Important Points for Interviews/Exams

### Greedy Choice Property & Optimal Substructure
- **Greedy Choice Property**: Local optimum leads to global optimum.
- **Optimal Substructure**: Required for correctness.

### Common Interview Questions
1. Implement Activity Selection + prove correctness.
2. Coin Change: Greedy vs DP, when does greedy fail?
3. Knapsack: 0/1 vs Fractional (why greedy fails in 0/1).
4. Frog Jump (similar to LeetCode Jump Game II).
5. Compare Greedy vs Dynamic Programming.

### Complexity Analysis (Must Know)
- Activity Selection: **O(n log n)**
- Coin Change: **O(number of denominations)**

## Recommended Order of Preparation

1. **Fundamentals** (Greedy Choice Property)
2. **Activity Selection** (Core + Proof)
3. **Money Counting / Coin Change**
4. **Knapsack** (Fractional vs 0/1)
5. **Frog Jumping**
6. Advanced (MST, Dijkstra, Huffman)
7. Practice 10-15 problems + Revision

**Focus**: Implementation + Proof of correctness + When Greedy fails.

---

**File generated from Week 9 Greedy Algorithms lecture.**