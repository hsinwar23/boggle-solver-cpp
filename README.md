# Microsoft Boggle Solver

## Overview
An optimized word-search algorithm engine implemented in C++ that finds all valid dictionary words on a $4 \times 4$ Boggle matrix board using recursive backtracking and Trie data structures.

## Key Highlights
* **Trie Data Structure:** Implemented a prefix-tree (Trie) loaded with 40,000+ dictionary words for $O(L)$ fast lookup and immediate search path pruning.
* **Backtracking Traversal:** Developed a 2D matrix traversal algorithm exploring 8-directional cell adjacency with visited-state tracking.
* **Performance:** Pruned dead-end prefix paths early, reducing matrix search latency down to milliseconds.

## Tech Stack & Tools
* **Language:** C++ (STL)
* **Concepts:** Data Structures & Algorithms, Trie, Recursive Backtracking, Matrix Traversal
