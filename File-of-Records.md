a file can span several pages.

The data in the pages of a heap file is not ordered in any way, and the only
guarantee is that one can retrieve all records in the file by repeated requests for the next record. Every record in the file has a unique rid, and every page
in a file is of the same size.

empty slots created by deleting a record from the heap file:

This task has two distinct parts: how to keep track of free space within a page and how to keep track of pages that have
some free space.

The idea here is that each tuple requires one additional bit of storage in the header. 