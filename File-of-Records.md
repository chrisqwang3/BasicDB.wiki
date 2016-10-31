a file can span several pages.

The data in the pages of a heap file is not ordered in any way, and the only
guarantee is that one can retrieve all records in the file by repeated requests for the next record. Every record in the file has a unique rid, and every page
in a file is of the same size.