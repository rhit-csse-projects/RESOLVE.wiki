# What is it?
The elaboration rule generator is found in `src/java/edu/clemson/rsrg/nProver/utilities/theorems/ElaborationRules.java`. It takes in a list of theorems & turns them into a list of elaboration rules (found in `src/java/edu/clemson/rsrg/nProver/utilities/theorems/ElaborationRule.java`). 

# Why have elaboration rules?
- We need to be able to do some boolean algebra on the contents of our theorems to account for all the different ways we can match them to the registry

For a worked example, see [Constructing Elaboration Rules - The Details](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-the-Elaborator#constructing-elaboration-rules---the-details).

# getMyElaborationRules
- Used in GeneralPurposeProver & RegistryCI
- Returns the list of elaboration rules that we generated.

# Important methods that aren't used externally
Feel free to make these private.
## cursedContainsAll
- Expressions contain a location. This prevents hashCode() from seeing them as equal. As a result, Set.containsAll() didn't do what we wanted & we had to roll our own solution. Feel free to remove this method if you can fix that.

## isDeterministic
- Returns true if all variables in our elaboration rule's resultant clause can be found in its precursor clauses. It's used to prevent us from generating bad rules.

## processPrecursors
- Breaks precursors with &and; into multiple precursors

## disjunctiveNormalForm
- Takes an implies rule and creates its disjunctive normal form variants (described in spring week 6 notes)

## createElaborationRules
- Does what it says on the tin.
- Theorems are transformed differently depending on their top level operator (=, implies, <=, etc)
- Transformations of note:
  - =: Creates 2 elaboration rules. The entire equals statement will be the resultant, & one side of the statement will be the precursor. This means the side that was matched will be made congruent to the other side
  - implies: Creates variants using disjunctiveNormalForm. If one side of an implies rule matches, the resultant will be added to the appropriate side of the registry (see Exp.Side for details)
  - or: Treated like an implies
  - <=: Makes an = rule , but only the left side can be a precursor
