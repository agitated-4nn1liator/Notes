Between high-level and low-level machine codes, many languages use a medium level language which is known as Intermediate Language(IL) or Intermediate Code.
The intermediate code is called bytecode, p-code, pseudo code or pseudo language.
**Features:**
* Intermediate languages are platform independent.
* It's typically written in assembly language or another low-level language. 
* It bridges the gap between high-level language and machine code that the computer understands.

**Need for Intermediate Language:**
* If a compiler does not have the feature to translate the source code into intermediate code while translating a source language to its target machine code, then a full native compiler is needed for each new machine.
* Using the generated intermediate code eliminates the need for a full native compiler for each new machine.
* By using code optimization techniques on intermediate code, it becomes easier to apply source code modifications to improve code performance.

**Advantages of Intermediate Code:**
* Offering a standard representation for code changes made before the final generation makes code optimization simpler.
* It makes the code portable across several programming languages and architectures, making debugging and maintenance much simpler.
* Intermediate code promotes platform independence and makes it possible for high level language constructs to be efficiently represented during compilation.

**Disadvantages of Intermediate code:**
* It adds complexity, overhead and potential optimization-related limits.
* It can be difficult to convert it to target code for various architectures.
* Debugging intermediate code might be more difficult than debugging the source code.

**Drawback:** One of the major drawbacks of using intermediate languages is the reduction in speed.
Interpreting an intermediate level code will be much slower than executing the translated code directly.
Examples of intermediate languages include PL/I, BASIC, FORTRAN.
