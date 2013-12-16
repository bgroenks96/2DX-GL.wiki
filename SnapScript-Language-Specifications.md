## Section II - Grammar

SnapScript's grammatical constructs follow very closely to that of other C-like languages.

### 2.1) Statements
_Functional and Definitive Statements_

A statement is command or declaration in the language that translates to one or more commands that the interpreter can directly process.  All statements that don't define a block (i.e. if conditional, for loop, functions) are called "expressions" and must be followed by a semi-colon:

    int n = 12; // variable assignment
    println("Hello World");  // function call
    n = 0;  // variable re-assignment
    break; // break command
    continue; // continue command
    return n;  // return command
All expressions in SnapScript ignore whitespace completely outside of individual keywords:

`int n=2` is the same as `int n = 2` or `int  n    =2`

There are two kinds of expressions in SnapScript: Functional and Definitive

A functional expression is a command or operation that may take any number of arguments:

    // both of the following are functional statements
    println("Hello World");
    return 0;
A definitive expression involves the assignment or definition of a variable or construct:

    int n = 2;
    n = 1;
_Operational Statements_

Statements that designate an operation that must be carried out on behalf of a segmented portion of code (i.e. a block) are called "operational statements"

    if(true) {} // if conditional
    for(int i=0;i<10;i++) {} // for loop
Operational statements always must have a given section of code delimited for the appropriate operation.

### 2.2) Delimiters
_Argument Delimiters_

Arguments or parameters for any given function definition/invocation or language operation are parenthesized:

    void MyFunction(int i) {} // Function declaration
    MyFunction(0);  // Function invocation
    if(true) {} // if block condition argument
    for(int i=0;i<10;i++) {} // for loop arguments
_Block Delimiters_

Segmented code, or "blocks,"  are used for defining functions and operational statements.  Blocks are always notated with brace delimiters:

    void MyFunction() { // start block
        // code for function
    } // end block
or for an if statement:

    if(cond) {
        // code to run if cond is true
    } else { // start block
        // code to run otherwise
    } // end block

### 2.3) Argument Lists

Arguments are listed in SnapScript using commas `,` to separate them:

    Function(arg0, arg1, argN...);