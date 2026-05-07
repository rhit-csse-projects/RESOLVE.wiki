# The Elaborator
The elaborator is one of the most important modules of the proving process. It is also one of the primary modules where we worked during our time on this project. The role of the elaborator is to apply elaboration rules to the registry.
|||
| ----- | ----- |
| **Inputs** | List of Elaboration Rules |
| **Outputs** | List of Rule Instances |
| **Dependencies** | Congruence Class Registry |

## General Process
- Loop through elaboration rules
- Attempt to match precursors to current registry contents
- Substitute matched variables into elaboration rules

## Elaboration Rules
An elaboration rule contains a list of one or more precursor clauses, and a resultant clause. In order for an elaboration rule to be applied, all precursors must match to something in the registry. Each precursor also contains metadata indicating whether it needs to match the antecedent or succeedent of the VC. For more information on elaboration rules, see the wiki article on the Elaboration Rules Generator.

## Rule Instances
A rule instance is based on an elaboration rule's resultant clause, and contains a special kind of expression called a hybrid expression. In a hybrid expression, each variable is replaced with a ClusterExp, which has the cluster accessor for the cluster that the variable bound to. These are eventually fed into TreeWalker to be added to the registry.

## Major Functions
### elaborate()

### matchExpression()

### ccMatchesExpression()

### matchLeafNodes()

## Matching process diagram
<img width="1700" alt="elaborator" src="https://github.com/user-attachments/assets/ea522fc1-1af4-424e-b37c-fc36f0a0d627" />

## Required Bindings


