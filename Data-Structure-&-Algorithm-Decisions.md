Data Structure & Algorithm Decisions

Hash Table (Separate Chaining)

A hash table was selected for storing contacts because:

- Lookup, insertion, and deletion are O(1) on average  
- Users search contacts frequently, so fast access is essential  
- Separate chaining provides reliable performance even with collisions  
- It supports storing full `Contact` objects inside each bucket

Conclusion:
The hash table provides the best alignment with user needs for instant lookup.

Sorting Algorithm — Merge Sort

Merge Sort was chosen because:

- It runs in **O(n log n)** in all cases  
- It handles large datasets efficiently  
- It is stable and predictable  
- It outperforms Bubble Sort O(n²)  
- Quick Sort has O(n²) worst case, which is undesirable

It is used when the user selects “Show All Contacts (Sorted)” in the menu.