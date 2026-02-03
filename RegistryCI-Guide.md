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