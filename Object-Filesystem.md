KMUD defines an object-oriented filesystem that abstracts the underlying storage.  File systems may live on disk, in memory, in a zip file, or in a database.  When you request a file or object or make a more traditional API request, the filesystem manager will create a wrapper object and return it.  This wrapper will in turn perform the requested I/O operations.

