#Scalar Expressions
* + : traditional addition for doubles and integers, concatenates strings and blobs, adds ticks to dates, and returns null for bool.
* - : traditional subtraction for doubles and integers, calculates the difference in ticks for dates, returns null otherwise.
* * : traditional multiplication for doubles and integers, returns null otherwise.
* / : traditional division for doubles and integers, returns null otherwise.
* /? : returns 'if x = 0 then 0 else y / x'
* % : traditional modular arithmetic for integers and doubles, returns null otherwise.
* ^ : raises a number to a power.
* >, <, >=, <= : traditional comparisons.
* == , != : equals and not equals
* AND, OR, XOR : traditional Boolean operations.
* !, -, + : unary operators, where '!' is the 'not' operator.
* <expression> IS NULL : true if the expression is null, false otherwise.
* <A> ?? <B> : returns A if A is not null, returns B otherwise.
* <A> ? <B> : <C> : C/C++/C# style 'if', returns B if A is true and C otherwise.
* <A> -> <type> : casts the variable A to a new type.
* CASE WHEN ... THEN ... WHEN ... THEN ... ELSE : traditional SQL style case statement; optimized better than nested ifs.
* Standard function library (coming soon ...)

#Matrix Operations
* + : Adds two matrices.
* - : Subtracts two matrices.
* * : Akin to adding, multiplies each element in A with the corresponding element in B. Not true matrix multiplication.
* / : Divides each element in a matrix with the corresponding element in another matrix.
* /? : Performs the check divide (described above) for each element in both matrices.
* ** : True matrix multiplication.
* ! : Inverts a matrix (unary operation)
* ~ : Transposes a matrix (unary operation)
* - : Negates each element in a matrix (unary operation)
* For +, -, *, /, and /?, the user can operate on scalar x matrix or matrix x scalar, and the operation will be performed on each matrix element.
* The function IDENTITY(type, <expression>) returns an identity matrix with diagonal equal to the expression.


