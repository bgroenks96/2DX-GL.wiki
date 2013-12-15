## Section I - Grammar

SnapScript's grammatical constructs follow very closely to that of other C-like languages.

### 1.1) Statements
All expressions that don't define a block (i.e. if conditional, for loop, functions) are called "statements" and must be followed by a semi-colon:

    int n = 12; // variable assignment
    println("Hello World");  // function call
    n = 0;  // variable re-assignment
    break; // break command
    continue; // continue command
    return n;  // return command
All statements in SnapScript ignore whitespace completely outside of individual commands:

`int n=2` is the same as `int n = 2` or `int  n    =2`

There are two kinds of statements in SnapScript: Functional and Definitive

A functional statement is a command or operation that may take any number of arguments:

    // both of the following are functional statements
    println("Hello World");
    return 0;
A definitive statement involves the assignment or definition of a variable or construct:

    int n = 2;
    n = 1;
### 1.2) Argument Lists

Arguments are listed in SnapScript using commas `,` to separate them:

    _Function_(_arg0_, _arg1_, _argN_, ...)