File stream objects have two more member functions that we can use for random file access.

tellp: returns the write position
tellg: returns the read position

pos = outfile.tellp();
pos = outfile.tellg();

This can be used to determine the number of bytes the file contains:
file.seekg(0L, ios::end);
int numBytes = file.tellg();

--------------------------------------------------------------------
If a program has read to the end of file, we must call the file stream objects clear member function before calling seekg or seekp functions. This clears the file stream objects eof() flag.