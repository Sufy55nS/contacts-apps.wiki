System Architecture

The application is divided into several Python modules to keep the design clear and maintainable.

`Contact` Class

Stores details for a single contact:

- `name`
- `phone`
- `email`
- `address`
- Optional: `company`, `birthday`

It also implements a `__str__` method to print the contact in a readable format.

`ContactBookHash`

Responsible for storing and managing all contacts using a hash table with separate chaining.

Implements:

- A hash function to map names to indexes  
- Collision handling using **separate chaining** (lists in each bucket)  
- `add_contact(contact)`  
- `search_contact(name)`  
- `delete_contact(name)`  
- `get_all()` to return a list of all contacts

`merge_sort` Module

Provides alphabetical contact listing:

- `merge_sort(contacts)` – sorts a list of `Contact` objects by name  
- Based on the classic **Merge Sort** algorithm (O(n log n))

`main.py` — CLI Program

Provides a text-based menu where the user can:

- Add a new contact  
- Search for a contact by name  
- Delete a contact  
- Show all contacts sorted alphabetically  
- Exit the program