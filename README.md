# Queue Problems in Java

This project contains solutions to common **Queue-based problems** implemented in Java.  
It demonstrates queue variations, including **queue using stacks** and **circular queue**.

---

## 📌 Problems Implemented

1. **Implement Queue using Stacks**  
   - Problem: Implement queue operations (`enqueue`, `dequeue`) using two stacks.  
   - Approach:  
     - Use one stack for enqueue operations.  
     - For dequeue, pop all elements from stack1 into stack2, return the top of stack2, then push back if needed.  
   - Time Complexity:  
     - Enqueue: `O(1)`  
     - Dequeue: `O(n)` (amortized `O(1)`)  

2. **Circular Queue Implementation**  
   - Problem: Implement a circular queue with fixed size `k`.  
   - Approach:  
     - Use an array of size `k`.  
     - Maintain `front` and `rear` pointers.  
     - Wrap around indices using modulo (`%`).  
   - Operations Supported:  
     - `enqueue(x)` → Insert element.  
     - `dequeue()` → Remove element.  
     - `Front()` → Get front item.  
     - `Rear()` → Get last item.  
     - `isFull()` / `isEmpty()` → Queue status.  

---

## 🛠️ Tech Stack
- **Language**: Java  
- **Concepts Used**: Queue, Stack, Array, Modulo Arithmetic  

---
