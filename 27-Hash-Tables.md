# Hash Tables

Are made up of a hash function and a table

The hash function take a the value of the inserted data, and generates a key.
The table is simply an array that stores the data.

The hash function takes the value of the element to be inserted and creates a hash based on some algorithm, and sticks that value into the array index of the hash.

Input value: `wood`
Output hash: `156`

So we insert the string `wood` into array index `156`

And so we can map all the words in the dictionary to array indexes.

When we want to look up the word `wood` we put it into the same hash and get the number `156` again, so we look up the index of `156` and we find the entry for `wood`. Since arrays are O(1) lookup we have stored a ton of data with O(1) lookup. This is extremely useful! 

### Hash tables should have a few VERY important properties:
#### consistent, repeatable 
  - does the same thing every time
#### uniformly distributed
  - prevents the table from having too many duplicate entries in a single array index
#### easy to compute


## Performance
Search: Average case: O(1) Worst case: O(n)
Insertion: Average case: O(1) Worst case: O(n)
Deletion: Average case: O(1) Worst case: O(n)

When collisions occur, which is apparently impossible to avoid, linked lists are generated at the indexes with duplicate hash values. This linked list can then be iterated in O(n) time, where n is the length of the list.

More reading here: 
https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/

And here: 
https://en.wikipedia.org/wiki/Hash_table

