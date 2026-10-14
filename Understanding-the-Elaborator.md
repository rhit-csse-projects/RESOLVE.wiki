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

## Constructing Elaboration Rules - The Details
The prover cannot directly use theorems from the .mt files. Each theorem (or corollary) found in a .mt file must be transformed into corresponding elaboration rules. The prover can then use these elaboration rules to augment a VC’s sequent that is currently stored in the Registry. The application of these elaboration rules (i.e., the theorems) will grow the sequent either in its antecedent (i.e., the givens) or the succedent (i.e., what has to be proved).

The prover has a Java class for storing and retrieving the elaboration rules and this class gets utilized during the proving process.

### Part 1 - Example Theorem from string theory

```text
Th17: ∀ α, β, γ: 𝕊𝕥𝕣, if (α)Is_Substring(β) and (β)Is_Substring(γ), then (α)Is_Substring(γ);
```

This theorem appears in String_Theory.mt as: Corollary Is_Substring_3_transitive

### Part 2 - Transform the theorem into disjunctive normal form (DNF)

**1. Rewrite Th17 written using logical operators ∧ and →:**

```text
Th17: ∀ α, β, γ: 𝕊𝕥𝕣 ((α)Is_Substring(β) ∧ (β)Is_Substring(γ) → (α)Is_Substring(γ))
```

**2. Use the following logical equivalence for implication to put Th 17 in DNF**

```text
(p → q) ≡ (¬p ∨ q)
```

- p corresponds to: (α)Is_Substring(β) ∧ (β)Is_Substring(γ)
- q corresponds to: (α)Is_Substring(γ)

Using deMorgans laws to transform the ¬p part:

```text
¬((α)Is_Substring(β) ∧ (β)Is_Substring(γ)) ≡ ¬(α)Is_Substring(β) ∨ ¬(β) Is_Substring(γ)
```

In DNF:

```text
Th17:∀ α, β, γ: 𝕊𝕥𝕣 (¬(α)Is_Substring(β) ∨ ¬(β) Is_Substring(γ) ∨ (α)Is_Substring(γ))
```

### Part 3 - Generate the elaboration rules

**1. Elaboration rules have the following form:**

```text
Precursor Clauses ↣ Resultant Clause
```

- The precursor clause side contains 1 or more clauses used for matching against a sequent VC
- The resultant clause contains just 1 clause
- When there are N total disjuncts, there will be N different elaboration rules generated, each of the N rules has a different disjunct as the resultant clause

**2. Th17 has 3 disjuncts.** Here are the general forms of the 3 elaboration rules to be constructed from Th17 (but they are not quite complete, see Step 3 below):

1. {(α)Is_Substring(β), (β) Is_Substring(γ)} ↣ (α)Is_Substring(γ)
2. {(α)Is_Substring(β), (α)Is_Substring(γ)} ↣ (β) Is_Substring(γ)
3. {(β) Is_Substring(γ), (α)Is_Substring(γ)} ↣ (α)Is_Substring(β)

Notice:

- Each of Th17’s disjuncts appears just once as the resultant clause of the ↣
- The other 2 disjuncts must appear as the precursor clauses

**3. There is one more step to constructing an elaboration rule.** So far in our construction we have ignored the negation (using ¬) of a disjunct (in the original theorem) and we’ve also ignored when a disjunct is not negated. We must take that into account.

The 3 elaboration rules below are now complete and take negation (and non-negation) into account with the 2 different superscripts: A and S

1. {(α)Is_Substring(β)<sup>A</sup>, (β) Is_Substring(γ)<sup>A</sup>} ↣ (α)Is_Substring(γ)<sup>A</sup>
2. {(α)Is_Substring(β)<sup>A</sup>, (α)Is_Substring(γ)<sup>S</sup>} ↣ (β) Is_Substring(γ)<sup>S</sup>
3. {(β) Is_Substring(γ)<sup>A</sup>, (α)Is_Substring(γ)<sup>S</sup>} ↣ (α)Is_Substring(β)<sup>S</sup>

**4. How to interpret the superscripts**

Recall that:

- the clauses that appear in the rule’s precursor clauses must match the current sequent contained in the Registry
- the single clause appearing as the resultant clause gets inserted into the sequent when the precursor clauses match

In the elaboration rule’s precursor clauses:

- Superscript A means the match must occur in the sequent’s Antecedent part
- Superscript S means the match must occur in the sequent’s Succedent part

In the elaboration rule’s resultant clause:

- Superscript A means insert the clause in the sequent’s Antecedent
- Superscript S means insert the clause in the sequent’s Succedent

**5. How A and S superscripts are determined**

In the elaboration rule’s precursor clauses:

- For a negated disjunct, that clause must match in the sequent’s antecedent, so add an A superscript
- If not negated disjunct, then the clause must match in the sequent’s succedent, so add a S superscript

In the elaboration rule’s resultant clause:

- For a negated disjunct, that clause must be added to the sequent’s succedent, so add a S superscript
- If not negated disjunct, then the clause must be added to the sequent’s antecedent, so add an A superscript

### Part 4 - The elaboration rules in diagram form

Rule #1: {(α)Is_Substring(β)<sup>A</sup>, (β) Is_Substring(γ)<sup>A</sup>} ↣ (α)Is_Substring(γ)<sup>A</sup>

![Elaboration rule 1: precursor matching and resultant insertion](https://raw.githubusercontent.com/wiki/rhit-csse-projects/RESOLVE/images/elaboration-rule-1.png)

For Rule #1 to match:

- in the Registry there must be a sequent with at least 2 Is_Substring clauses in the antecedent with terms Tm1, Tm2, and Tm3 as indicated in the diagram
- α must match Tm1, β must match Tm2, and γ must match Tm3 in the location indicated

Rule #2: {(α)Is_Substring(β)<sup>A</sup>, (α)Is_Substring(γ)<sup>S</sup>} ↣ (β) Is_Substring(γ)<sup>S</sup>

![Elaboration rule 2: precursor matching and resultant insertion](https://raw.githubusercontent.com/wiki/rhit-csse-projects/RESOLVE/images/elaboration-rule-2.png)

Rule #3: {(β) Is_Substring(γ)<sup>A</sup>, (α)Is_Substring(γ)<sup>S</sup>} ↣ (α)Is_Substring(β)<sup>S</sup>

![Elaboration rule 3: precursor matching and resultant insertion](https://raw.githubusercontent.com/wiki/rhit-csse-projects/RESOLVE/images/elaboration-rule-3.png)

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


