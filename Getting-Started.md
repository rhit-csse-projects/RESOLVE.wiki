# Getting Started

## Installing dependencies

### Java

Ensure you have Java 17 or 21 installed on your machine. If you have multiple version of Java on your machine, please check to make sure your terminal uses 17 or 21. You can check this using the command: "java --version"

### Maven

We utilize the Maven command line to compile and build our project. Your IDE may have Maven installed but the project has custom Maven commands that will not be suppported by your IDEs maven. You can install the Maven command line [here](https://maven.apache.org/download.cgi) Once you download the files, add the bin folder to your machine's PATH variables

To confirm that this done correctly, open a terminal and run: "mvn -v". If it runs with the right version, you installed it correctly.

### IntelliJ

This program has been developed with Intellij as the IDE, due to the incoporation of the ANTLR plugin. The ANTLR plugin is responsible for building the lexer and parser (described below) into usable Java classes. You can attempt to get this to work on different IDE, but at your own risk.

## Setting up the repository

Due to the repository having a submodule repository, cloning the repository will be a slightly different than the standard method. This is because the standard git clone doesn't clone the submodule repository.

1. git clone \<git link>
2. Change your working directory into the project folder and run the command: git submodule init
3. Then run the command: git submodule update --recursive
4. Confirm that the "RESOLVE-Workspace" folder is not empty

## Main Flow of the Program

Here is a diagram for the flow of code 

![FlowOfCode](https://github.com/user-attachments/assets/65c00b03-a129-4555-a3e5-99247aeb1afe)

The code that is inputted into the compiler is located in the .rb file. The .rb files can be found in the RESOLVE-Workspace/Main/Concepts folder. There are quite a few examples there. The code goes through the analysis pipeline, which takes the code and puts each element of the code into a hierarchical structure. This is what the ANTLR plugin is for. It takes the lexer which is a list of defined keywords that exist in .rb files and the parser, which is what dictates the structure of the code inputted into the compiler. If the code inputted doesn't follow that structure, the program will exit with an error regarding the input syntax. 

After going through the Analysis Pipeline, the next step if not translating is generating the verifying conditions (VCs). This is the step where the compiler goes through the elements of the code and generates the verifying conditions based on those elements. Those will be stored in a .asrt file, which would be located in the directory where the .rb file is located in. After VC generation, the next step if the argument flag is provided is to go through the prover pipeline. There are two pipelines because the "Prover Pipeline" is the old prover that can only do prove simple VCs. The "New Prover Pipeline" is the new prover that will eventually be able to prove more complex proofs. The outcomes of any of those provers will be stored in a .proof file which is stored in the directory that the .rb file is located in.

## Building the Program

These instructions are primarily for Intellij but some parts may for other IDEs. The progrem is built using Maven. On the right side, there should be a vertical set of buttons. There should be a button labeled "M" for Maven. Click on that and you should see a folder titled "RESOLVE". Click on that and then click on Lifecycle and you should see a bunch of options. The main ones that you want to find is "clean" and "compile". Clean will delete any recent build for the program. This is a nice option in case you need to reset the IDE when building the program. Compile will build the program and will auto-create necessary Java files such as ResolveLexer.java to run the compiler. **You must use the Maven compile before attempting to run the compiler.**

## Generating VCs using the Compiler

Go the src/java and go to Main. On the top right of your screen, you should see the "Run" button and on the left of it should be an option to edit Run Configurations. Click on that and a pop-up window. Click on the plus button to add a new configuration. This configuration will be for an application so click on the Application option and after that click on Main. This will populate most of the necessary fields. In order to pass an .rb file into the compiler, you need to add the argument "-VCs" into the argument lines and then after a space provide the .rb file. **Do not provide the full path to the file, just the name. You will provide the directory for the file in the working directory text box.** After doing that, your configuration window should look like the image below: 

<img width="604" alt="config_window" src="https://github.com/user-attachments/assets/95e4a013-4b51-42b1-8213-d2c16ee20c6f" />



The working directory for this example is ../RESOLVE/RESOLVE-Workspace/Main/Concepts/Stack_Template.

Click Run and after at most a minute, the program will finish and you can locate the .asrt file in the folder of the working directory.

## Generate Visual Output of the Analysis Pipeline

If you want to see the output of the .rb code and see how the compiler stores each element, you can see it by passing "-exportAST" into the list of arguments. The config for this should look similar to the image below:

<img width="601" alt="graph_config" src="https://github.com/user-attachments/assets/2ae389df-7657-4924-8ad4-2f59c8de4c7b" />


This will generate a file (.gv) with GraphViz code in the directory where the .rb file is located. Use an online renderer such as this one linked [here](https://dreampuf.github.io/GraphvizOnline/) to render it.

## Running the prover

Since there are two different version of the prover, there are two different flags to run the two provers. To run the simple prover, you will add the "-sprove" flag to argument list and for the new prover, add "-ccprove". You can't run both simultaneously. It should something like the image below:

<img width="605" alt="prover_config" src="https://github.com/user-attachments/assets/21dafc7d-8c9e-4b96-baa9-98b73873a7a2" />

## Running tests for the project

To run the tests in the Maven project, reopen the Maven menu bar. If you don't know how to open this, refer to "Building the Program". Go to Lifecycle and click on test. The tests do take a while and can take up to 5 minutes to run all tests, so don't get alarmed if the tests are taking a while to run.





