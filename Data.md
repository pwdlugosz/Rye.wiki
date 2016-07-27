# Cells
The fundamental unit of data storage in Rye is called a cell. A cell is a 16 byte C# value type that acts as a tagged union:
* Byte 0 holds the data type information
* Byte 1 determines if the value is null or not
* Bytes 2-9 hold the Boolean, double, date-time, and integer values (64 bit); this will also store the hash code and length of string and byte[] values.
* Bytes 10 and 11 are not in use
* Bytes 12-15 hold a pointer to either a string variable or a byte array
The six fundamental data types in Rye are (.Net name): BOOL (Boolean), INT (long), DOUBLE (double), DATE (DateTime), STRING (string), BLOB (byte[]).

Within the C# source code, developers can access additional variables: UINT (ulong), INTA (int at byte position 2-5) and INTB (int at byte position 6-9). UINT is used to quickly determine if two cells are not equal; INTA and INTB are used for dense data coding.

# Records







