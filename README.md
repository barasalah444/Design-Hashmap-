# Design-Hashmap-

# Custom HashMap Implementation in Python

A custom HashMap data structure built from scratch in Python using Separate Chaining for collision resolution.

## Features

- **put(key, value)**: Inserts or updates a key-value pair.
- **get(key)**: Returns the value for a key, or -1 if it does not exist.
- **remove(key)**: Removes the key-value pair if present.

## Technical Overview

- **Hash Function**: Key mapping uses modulo indexing (`key % 1000`).
- **Collision Resolution**: Handled via Separate Chaining using sub-lists within each bucket.

## Complexity Analysis

| Operation | Average Case | Worst Case |
| :--- | :---: | :---: |
| put | O(1) | O(N) |
| get | O(1) | O(N) |
| remove | O(1) | O(N) |



