Markdown

# CMPSC 200: Memory Structures in C

## 📌 Project Overview
This project explores low-level memory management and dynamic data structures in **C** for the **Raspberry Pi Pico**. It focuses on the transition from high-level abstractions to manual control over the **Stack** and **Heap**, utilizing pointers and structs to build resilient data systems.
# Memory Structures in C — CMPSC 200

This is a personal coursework project that explores manual memory management and dynamic data structures in C. The implementation was designed with minimal-hardware constraints in mind (Raspberry Pi Pico was the target for deployment and testing), but all concepts are applicable to standard desktop C development.

## What I implemented
- A simple singly-linked list with nodes defined as:

    ```c
    struct values {
            int value;
            struct values *next;
    };
    ```

- Functions to allocate and link nodes on the heap, remove nodes below a configurable threshold, measure list length and approximate memory footprint, and deallocate the list correctly.
- A circular linked-list variant where the tail points back to the head; traversal and deletion logic were adapted to handle the circular topology safely.

## Key technical points
- Node allocation and deallocation use `malloc()` and `free()`; every created node is accounted for and freed during cleanup.
- Converting the list to a circular form required updating removal logic so that removing the head also re-links the tail to the new head.
- Traversal of circular lists uses a `do { ... } while (ptr != head);` pattern to visit each node exactly once without risking an infinite loop.

## Challenges and lessons learned
- Small changes in list topology (linear → circular) require rethinking stopping conditions and pointer updates—these are easy places to introduce bugs.
- On constrained hardware, minimizing heap usage and ensuring deterministic cleanup are essential; tracking list size and freeing nodes promptly helped avoid resource issues.

## How I verified the work
- I built the list from a fixed dataset (an input array processed into nodes), checked list integrity after insertions and removals, validated circular linking behavior, and confirmed that a full deallocation loop freed every node.
