SnapScript is a runtime-compiled scripting language built for the Snapdragon2D game library and meant to allow for quick, streamlined programming of game logic.  The source code is compiled into a middle-level bytecode instruction set that's loaded into memory and available for execution on demand.

The contents of this page deal primarily with code from the **com.snap2d.script** API package.

The language is entirely functional with syntax derived mostly from C.  Script code is executed by looking up a particular function by its String name (i.e. "MyFunction") in the ScriptProgram and passing the returned Function object to ScriptProgram's `invoke` method.  The code within each function is compiled and stored separately, so any function within the script file(s) may be called as an "entry point."  A program written in SnapScript is, in a sense, highly modular.  There isn't necessarily a defined start or end point.  There is no main method and there is no strict definition of program flow.  A SnapScript is simply a collection of functions that can work together or independently to process data or perform operations in conjunction with the calling Java code.

It's important to note the heavy reliance SnapScript has on your Java code.  There are only four data types (int, float, string, bool) and no support for handling Objects.  You may, however, call both static and non-static Java code from SnapScript functions.  SnapScript can, therefore, be very useful for processing or storing data for position, time, scale, messages, events, etc.  The API provides static utility classes (**com.snap2d.script.lib**) that allow script code to perform more complex math operations, store/retrieve global variables (also accessible by Java code), print output, and more.

The ScriptProgram class is the main control for loading SnapScript code for use by your Java program.  Each source file (although there doesn't necessarily have to be a file) must be loaded into a ScriptSource object and passed to the ScriptProgram constructor.  The `compile` method must then be called to compile the source code into bytecode that the ScriptEngine will execute.  The engine then must be initialized by calling `initRuntime`.

Let's use the following SnapScript code:

    void MyFunction(int n) {
        println("Your number is '|n|'"); /* println is a linked Java function from ScriptUtils.
                                          * you can wrap a variable name in a string with the pipe '|'
                                          * character to reference it from within the string literal.
                                          */
                                         
    }

Now the Java code to setup the program:

    ScriptSource src = new ScriptSource("...insert source code here...");
    ScriptProgram prog = new ScriptProgram(true, src);
    boolean success = prog.compile();
    if(success) {
        prog.initRuntime(false);
    } else {
        System.err.println("Compilation failed");
        prog.getLastCompileError().printStackTrace();
    }

You run SnapScript code by invoking a specific function.  To do this, you must first obtain the Function object from your ScriptPrgoram.

`Function f = prog.findFunction("MyFunction", Integer.class) // MyFunction has 1 int parameter`

Then you can call the function with the invoke method:

`prog.invoke(f, 1024)`

The output should read `Your number is '1024'`