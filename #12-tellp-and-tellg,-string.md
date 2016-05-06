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
--------------------------------------------------------------------
Unline pointer based char* strings, string objects are not necessarily null terminated.

string name("Subject");
string name(7, "A"); //(# of characters, "char")
string name="Subject"; //same as the first one
string name; //empty string

Length of the string can be retrieved with the size or length functions. 
We can use subscript operator [] with the strings to access and modify individual characters.

string name("Subject");
name[1] = "o";
int local = name.size(); //7
name[local-1] = "k";
cout << name; //Sobjeck