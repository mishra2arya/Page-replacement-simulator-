The Page Replacement Simulator using LRU and Optimal Page Replacement Algorithms is
a C++-based application developed to simulate the working of virtual memory management in an operating system.
The project demonstrates how pages are loaded into physical memory (frames) and how different page replacement algorithms decide
which page should be replaced when the available memory becomes full.
In modern operating systems, virtual memory enables the execution of programs that are larger than the available physical memory.
Since the number of memory frames is limited, an efficient page replacement strategy is required to minimize page faults 
and improve overall system performance. This project provides a practical implementation of two widely used 
page replacement algorithms: Least Recently Used (LRU) and Optimal Page Replacement.
The simulator allows users to enter the process size, page size, number of physical frames, and a page reference string.
It calculates the number of pages, internal fragmentation, page hits, page faults,
and hit ratio while displaying the step-by-step execution of the selected algorithm.
It also compares the performance of the LRU and Optimal algorithms, helping users understand their behavior and efficiency.
The project has been implemented using C++ and makes use of important Data Structures and Algorithms
(DSA) concepts such as Vectors (Arrays), Hash Map (unordered_map), Doubly Linked List, Searching, Traversal, Pointers,
Dynamic Memory Allocation, and Object-Oriented Programming (OOP). The use of a Hash Map and Doubly Linked List
enables an efficient implementation of the LRU algorithm with average O(1) page lookup and update operations.
This project serves as an educational tool for students to understand virtual memory management, page replacement 
techniques, and the practical application of DSA concepts in solving real-world operating system problems.
