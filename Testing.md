Testing

Testing was used to confirm that the data structures and algorithms behave as expected.

The main areas tested were:

Add + Search

- Ensure that when a `Contact` is added, it can be found again using `search_contact(name)`.
- Confirms that the hash function and separate chaining work correctly.

Delete

- Ensures that `delete_contact(name)` removes the contact from the correct bucket.
- After deletion, searching for that name should return `None`.

Merge Sort (Alphabetical Listing)

- Given a list of unsorted contacts, `merge_sort()` should return them in alphabetical order by name.
- This confirms the correctness of the Merge Sort implementation.