Unfinished specification attempt for the JAPL bytecode.

# Goals

1. Well documented
2. Fast to create and read on a single pass, so the file does not need to appear in memory at 
   once
3. When a malloc would be necessary to implement a (de)serializer, always know the size first
4. Should not prioritize portability - it is not meant to be a way of distributing code
5. Should allow easy caching - unchanged source should not need recompiling
6. The structure should be well defined - no reserved words should be needed to parse
7. Extra words should be added though for sanity checks (however they are not reserved, and
   can appear at other places)

JAPL bytecode consists of several parts:

- header
- object list
- chunk list

# Lists

Every list is to be serialized the same way:
1. A word indicating that it is a list
2. Length of a single element of the list in number of bytes (uint32 memcopied)
    - The actual type depends on context, since the bytecode is well defined
3. Number of elements of the list (uint32 memcopied)
4. All elements of the list

# Hashes

maybe sha2 is fast enough?

# Header

Should contain the following information:

1. hash of this entire file besides this hash itself
    - checked at the end
2. JAPL git commit (inserted during compilation of the compiler/vm; (20 bytes)
    - for debugging purposes only
3. JAPL version number (list of char)
    - different version number means that the bytecode should be discarded
4. full path of the source file (list of char)
    - only as debugging information
5. hash of source file
    - a good way of checking for changed source files (hashing can be done while reading the source file from the disk)
    - can also identify source files, when the timestamp is recent without name/full path which can be changed without affecting the resulting bytecode (besides the header)
6. timestamp of hash creation
    - if too old, it will not be used for caching

# Object

# Chunk

The components encoded are:

- constants
    - list of references to objects
- code
    - list of instructions
- line information