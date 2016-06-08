**Abstract Syntax Tree (AST)**: A tree representation of the syntactic structure of the project's source code. During the first stage of Rosyln's compiler pipeline the source code is tokenized and parsed into syntax that follows the language grammar. Rosyln then exposes this to the user through a set of APIs. Semdiff uses this set of APIs in order to locate False-Positives and False-Negatives.

**Analyzer**:  The entry point to SemDiff is an override of `DiagnosticAnalyzer` provided by the Roslyn framework.

**False-Negative**: Errors that occur when one developer makes a non-semantic change (i.e., moves a function) and another makes a semantic change that conflicts (i.e., edits the contents of the function). When the pull request is merged (using text based tools), it will result in conflict even though semantic changes were only created by the latter developer.

**False-Positive**: Error that occurs when one developer writes code that calls a function and creates a pull request while another developer creates a semantic change in the function that the previous developer depends on. This can change the actual functionality to differ from what is expected by the first developer even though the changes may merge (using text based tools) without warning. This can create subtle runtime bugs that can be difficult to detect. A false-positive is not caught by text-based diff software.

**Local Cache**: `.semdiff` directory created at the root of the repo containing a cache of all the C# files that are contained in pull requests as well as a configuration file.

**[[Roslyn Compiler|http://roslyn.io]]**: “Roslyn provides open-source C# and Visual Basic compilers with rich code analysis APIs. It enables building code analysis tools with the same APIs that are used by Visual Studio.” – Roslyn Readme

**Semantics**: The meanings of a programs various elements. 

**Syntax**: The set of rules that defines a correctly structured fragment of code in a language.


**Tree**: The `SyntaxTree` provided by Roslyn. `SyntaxTree` is the abstract syntax tree used by the compiler, SemDiff uses the trees in the analysis.