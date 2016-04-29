fileObject.write(ddress, size);

char letter = 'A';
file.write(&letter, sizeof(letter));
char data[]={'A','B','C','D'};
file.write(data, seizeof(data));

-----------------------------------

In order to open and read the binary values:
fileObject.read(address, size);

char letter;
file.read(&letter, sizeof(letter));

char data[4];
file.read(data, sizeof(data));

-----------------------------------

Writing data other than Char to binary file
read and write functions expect the first argument to be a pointer to a char.
We must use Type-Cast if we use another datatype.