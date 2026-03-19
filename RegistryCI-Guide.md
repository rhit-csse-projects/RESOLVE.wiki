### How to Run: 

The recommended way to run is by running from Main.java using the -registryCI command instead of the -sprove flag. This will run using the registryCI Pipeline, and pull theorems derived from the .rb file and the workspace directory to be used when you run elaborations on your VC. You will not generate VCs from this .rb file, but you can build your own custom VCs by using the commands to register your custom VC.

You can also run from the main method in RegistryCI.java but you will not have access to theorems and running elaborations.

### Commands: 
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

Here is VC_04 of Obvious Flipping: 

`(S'' = (<Next_Entry''> o S')), (1 <= |S''|), (S = (Reverse(Temp'') o S'')) |- (S = (Reverse((<Next_Entry''> o Temp'')) o S'))`

```
NU
RV S''
RV Next_Entry''
RV S'
RV 1
RV Temp''
RV S

A 2
A 3
NU
RF o

A 1
A 7
U
RE

A 1
NU
RF ||

A 4
A 8
U
RF <=

A 5
NU
RF Reverse

A 10
A 1
NU
RF o

A 6
A 11
U
RE

A 2
A 5
NU
RFS o

A 12
NU
RFS Reverse

A 13
A 3
NU
RFS o

A 6
A 14
U
RES

P
```

```
=== Congruence Classes ===
CC1 -> S''  | o CC3, CC2
CC2 -> Next_Entry'' 
CC3 -> S' 
CC4 -> 1 
CC5 -> Temp'' 
CC6 -> S  | o CC1, CC10
CC7 -> S''  | o CC3, CC2
CC8 -> || CC1
CC9 -> <= CC8, CC4
CC10 -> Reverse CC5
CC11 -> S  | o CC1, CC10
CC12 -> o CC5, CC2
CC13 -> Reverse CC12
CC14 -> o CC3, CC13
CC15 -> = CC14, CC6
```

Then, we run `M 11 14`

We prove the VC