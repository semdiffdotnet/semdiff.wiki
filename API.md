# Inside SemDiff

## Terms

Term|Description
----|-----
Local Cache | `.semdiff` directory created at the root of the repo containing a cache of all the files that are contained in pull requests as well as a configuration file.
Analyzer | The entry point to the analyzer is the SemDiffAnalyzer class
Tree | The `SyntaxTree` provided by Roslyn. `SyntaxTree` is the abstract syntax tree used by the compiler, SemDiff uses the trees in analysis.

## Project Structure

The SemDiff solution (sln) contains the following projects

Name | Purpose
-----|--------
SemDiff.Core | Implements analyzer interface, and all supporting functionality
SemDiff.Test | VSTest project
SemDiff.Vsix | Extension project used for debugging

## Major Components

SemDiff can be divided into three major components:

 * Interaction with GitHub, maintaining the local cache, and indentifying the files that belong in a repo
 * Analysis of the data from GitHub and from the analyzer
 * Conversion of detected conditions into `Diagnostic`s that are reported 

The components are connected by the `SemDiffAnalyzer` class. This class is the entry point for the analyzer. [Documentation for `DiagnosticAnalyzer`s can be found on the rosyln Wiki.](https://github.com/dotnet/roslyn/blob/master/docs/analyzers/Analyzer%20Actions%20Semantics.md) SemDiff is run on every compliation of the project (`CompilationAction` call back).

The following steps happen when SemDiff's `OnCompilation` method is called:
 1. A mapping between repos and trees is constructed
    * In common case is that there will be one repo, however nothing prevents a project being stored in multiple repos
    * Trees that are not contained in a repo will be filtered out. Often temporary files are included in in the compilation however they do not need to be analyzed.
    * A new repo instance is created if a new repo is found
 2. The GitHub data is updated for each repo
 3. Each syntax tree for each repo is Analyzed

## Dependencies

### LibGit2Sharp

TODO