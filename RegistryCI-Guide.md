### How to Run: 

The recommended way to run is by running from Main.java using the -registryCI command instead of the -sprove flag. This will run using the registryCI Pipeline, and pull theorems derived from the .rb file and the workspace directory to be used when you run elaborations on your VC. You will not generate VCs from this .rb file, but you can build your own custom VCs by using the commands to register your custom VC.

You can also run from the main method in RegistryCI.java but you will not have access to theorems and running elaborations.

### Commands (you can see this by running `?`): 
```
== Antecedent Commands ==
RV <symbol>      - Register Variable/Constant (antecedent leaf)
RF <symbol>      - Register Function/Operator (antecedent, uses arg list)
RE               - Register Equals (antecedent) - makes args congruent

== Succedent Commands ==
RVS <symbol>     - Register Variable/Constant (succedent leaf)
RFS <symbol>     - Register Function/Operator (succedent, uses arg list)
RES              - Register Equals (succedent, reflexive check)
RLES             - Register Less-Than-Equals (succedent, reflexive check)

=== Level Commands ==
U                - Mark next registration as Ultimate (root level)
NU               - Mark next registration as Non-Ultimate (nested)

== Generic Commands ==
A <designator>   - Append class designator to argument list
M <CC1> <CC2>    - Make two classes congruent
P                - Check if proved
D                - Display all congruence classes
DA               - Display argument list
RA               - Remove last arg from argument list
G                - Display all roots
?                - Show this help
Q                - Quit
```

