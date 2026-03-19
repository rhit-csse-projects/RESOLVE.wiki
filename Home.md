Welcome to the RESOLVE wiki!

## Getting Started
You can find the installation guide here: [Getting Started](https://github.com/rhit-csse-projects/RESOLVE/wiki/Getting-Started)

## Flags
The basic resolve command takes a file path relative to your current working directory. There are various flags availible to control the behavior of the compiler.
|Flag   |Name   |Description|
|-------|-------|-------|
|`-registryCI`|RegistryCI|Replaces the -sprove flag to use the RegistryCI pipeline. This builds a theoremStore with the theorems derived from the .rb file, but allows you to build your own VCs via registering in the Congruence Class Registry with RegistryCI Commands, and running elaborations|
|`-help`|Help|Print flags. **BUG:** Only seems to work when paired with -debug|
|`-xhelp`|Extended Help|Print all flags, including those only useful to the developers **BUG:** Only seems to work when paired with -debug|
|`-VCs`|Generate VCs|RESOLVE will generate a `.asrt` file containing the VCs to be proved|
|`-PVCs`|Preformance VCs|Tells the compiler to generate performance VCs.|
|`-sprove`|New Prover|RESOLVE will attempt to prove the code using the new prover|
|`-ccprove`|Congruence Class Prover|RESOLVE will attempt to prove using the congruence class prover|
|`-timeout`|Timeout|Specifies number of milliseconds before skipping proving a VC.|
|`-num_tries`|Num Tries|Specifies number of failed VCs before halting the prover.|
|`-javaTranslate`|Java Translate|The main translator flag. Tells the compiler convert RESOLVE source code to Java source code.|
|`-javaTranslateClean`|Java Translate (No Cache)|Tells the compiler to regenerate Java code for all supporting RESOLVE source files.|
|`-cTranslate`|C Translate|The main translator flag. Tells the compiler convert RESOLVE source code to C source code.|
|`-cTranslateClean`|C Translate (No Cache)|Tells the compiler to regenerate C code for all supporting RESOLVE source files.|
|`-exportAST`|Export AST|Exports the AST for the target file as a .dot file that can be viewed in Graphviz|
|`-debug`|Debug|Verbose logging for debug purposes|
|`-debugOutToFile`|Debug to File|Tells the compiler to print debugging messages from the compiler output to a file.|
|`-populatorDebug`|Populator Debug|Tells the compiler to print out `Populator`/`TypeGraph` information messages.|
|`-translateDebug`|Translator Debug|Tells the compiler to print out `Translator` information messages.|
|`-stacktrace`|Print Stack Traces|Tells the compiler to print compiler exception's stack traces.|
|`-printModule`|Print Modules|Tells the compiler to print the module we are compiling.|
|`-addConstraints`|Add Constraints|Add constraints as givens **NOTE: Mislabled in JavaDoc comment**|
|`-workspaceDir`|Worskpace Dir|Tells the compiler the RESOLVE workspace directory path.|
|`-noFileOutput`|No File Output|Tells the compiler not to output anything to file.|

## Command Interpreter
See [Using the Registry Command Interpreter](https://github.com/rhit-csse-projects/RESOLVE/wiki/Registry-CI-Guide)

## Project Structure
The following UML diagram models the nProver, init, and vcgeneration packages. It also includes portions of other packages needed to adequately describe them.


![uml](https://github.com/user-attachments/assets/fe542b6b-9c66-494c-9697-fd23fa1a9457)
