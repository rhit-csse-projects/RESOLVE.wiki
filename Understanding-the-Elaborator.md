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
This is the function that initiated the elaboration process. It is responsible for looping through all of the precursors, splitting precursors with "=", handling required bindings, and printing debug outputs. It calls matchExpression() on each precursor to begin the actual matching process. It also keeps track of whether all the precursors for a given elaboration ruole have matched, and generating rule instances if so.

### matchExpression()
This is the first step in actually matching things. It first handles some edge cases like the precursor being a constant. If the precursor's top level expression is a function, it identifies the correct variety and begins looping through relevant CCs. For each cluster CC, it calls ccMatchesExpression() to recursively check if the precusor tree matches. For more information about Clusters, CCs, and Varieties, read the wiki article on the Congruence Class Registry.

### ccMatchesExpression()
This is the recursive function that actually walks down the tree of the precursor expression, checking the registry as it goes. It begins by looping through the stand for the expression's operator. For each cluster in the stand, it needs to check if the cluster's arguments match the exp's subexpressions. If a subexpression is a function, then this triggers a recursive call. If the subexpression is a variable or a constant, matchLeafNodes is called to handle this(). For more information about Stands, read the wiki article on the Congruence Class Registry.

### matchLeafNodes()
This is the function that checks if constants and variables in the precursor match to a given cluster in the registry. It also handles checking against required bindings. For a constant, this is as simple as checking the cluster accessor in expLabels. A variable that is not listed in required bindings is an automatic match, because it can contain anything. A variable listed in required bindings can only match to the cluster it previously matched to.

## Required Bindings
In certain cases, the elaborator needs to match multiple related expression, such as when there are multiple precursors in an elaboration rule. In these cases, it's important to ensure that the variables in the related expressions match to the same things. Basically, if "x" matches to something in one expression, it needs to match to the same thing in all related expressions. To do this, the bindings from the first matching run are passed into the "requiredBindings" parameter on the next run. The matcher will not match unless the variables it finds match to the same cluster as the one listed in requiredBindings.

### Example

**Note:** This process is flawed. See issue #64 for more details.

Precursors: [(m <= n), (o <= m)]
Resultant: (o <= n)

Elaborator finds 4 matches for (m <= n)
| Match | Required Bindings | Result |
| ---------- | ------------ |  ------------ |
| 1   |  | m = CC3, n = CC1|

The elaborator now need to match (o <= m), and needs to do so with the bindings for each match of the first precursor. This requires an additional pass

| Match | Required Bindings | Result |
| ---------- | ------------ |  ------------ |
| 1_1   | m = CC3, n = CC1  | m = CC3, n = CC1, o = CC2 |

At this point, a RuleInstance is generated and applied to the registry.

## Matching process diagram
<img width="1700" alt="elaborator" src="https://github.com/user-attachments/assets/ea522fc1-1af4-424e-b37c-fc36f0a0d627" />


