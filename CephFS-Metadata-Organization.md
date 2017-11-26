CephFS uses an unordered map resolve inode numbers to inodes. The inode number is set in the filepath component of the request from the client. But inside the metadata server is a function called `path_traverse()` that starts the base inode and pulls the directory and checks it entries; it searches for missing data or invalid requests. If it finds nothing wrong with the access, it returns true.

There important data structures are:
- `inode_map`: maps inode numbers to inodes