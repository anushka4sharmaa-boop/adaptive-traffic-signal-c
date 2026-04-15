Project: Smart Traffic Management System
Language: C (C99)
Core Concept: Traffic light simulation using Circular Queues to manage vehicle flow.
Key Logic: Dynamically extends Green Light duration if the queue length exceeds a specific threshold.
Data Structure: Circular Array Queue (FIFO) for efficient vehicle insertion and deletion.
Simulation: Models a 4-way junction (North, South, East, West).
Build Command: gcc smart_traffic.c -o smart_traffic
Run Command: ./smart_traffic
Output: Console-based display showing queue depth, adaptive green time, and vehicles served per cycle.
Objective: Minimize wait time and optimize intersection throughput using adaptive algorithms.
