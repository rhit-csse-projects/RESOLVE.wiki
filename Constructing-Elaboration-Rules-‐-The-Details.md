Constructing Elaboration Rules - The Details

The prover cannot directly use theorems from the .mt files. Each theorem (or corollary) found in a .mt file must be transformed into corresponding elaboration rules. The prover can then use these elaboration rules to augment a VC’s sequent that is currently stored in the Registry. The application of these elaboration rules (i.e., the theorems) will grow the sequent either in its antecedent (i.e., the givens) or the succedent (i.e., what has to be proved).

The prover has a Java class for storing and retrieving the elaboration rules and this class gets utilized during the proving process.

Part 1 - Example Theorem from string theory

Th17: ∀ α, β, γ: 𝕊𝕥𝕣, if (α)Is_Substring(β) and (β)Is_Substring(γ), then (α)Is_Substring(γ); 
This theorem appears in String_Theory.mt as: Corollary Is_Substring_3_transitive

Part 2 - Transform the theorem into disjunctive normal form (DNF)

1) Rewrite Th17 written using logical operators ∧ and →:
Th17: ∀ α, β, γ: 𝕊𝕥𝕣 ((α)Is_Substring(β) ∧ (β)Is_Substring(γ) → (α)Is_Substring(γ))

2) Use the following logical equivalence for implication to put Th 17 in DNF
(p → q) ≡ (¬p ∨ q)
p corresponds to: (α)Is_Substring(β) ∧ (β)Is_Substring(γ)
q corresponds to: (α)Is_Substring(γ)

Using deMorgans laws to transform the ¬p part:
 ¬((α)Is_Substring(β) ∧ (β)Is_Substring(γ)) ≡ ¬(α)Is_Substring(β) ∨ ¬(β) Is_Substring(γ)

In DNF: 
Th17:∀ α, β, γ: 𝕊𝕥𝕣 (¬(α)Is_Substring(β) ∨ ¬(β) Is_Substring(γ) ∨ (α)Is_Substring(γ))


Part 3 - Generate the elaboration rules

1) Elaboration rules have the following form:
Precursor Clauses ↣ Resultant Clause   

The precursor clause side contains 1 or more clauses used for matching against a sequent VC
The resultant clause contains just 1 clause
When there are N total disjuncts, there will be N different elaboration rules generated, each of the N rules has a different disjunct as the resultant clause

3) Th17 has 3 disjuncts. Here are the general forms of the 3 elaboration rules to be constructed from Th17 (but they are not quite complete, see Step 4 below):

{(α)Is_Substring(β), (β) Is_Substring(γ)} ↣ (α)Is_Substring(γ)
{(α)Is_Substring(β), (α)Is_Substring(γ)} ↣ (β) Is_Substring(γ)
{(β) Is_Substring(γ), (α)Is_Substring(γ)} ↣ (α)Is_Substring(β)

Notice:
Each of Th17’s disjuncts appears just once as the resultant clause of the ↣
The other 2 disjuncts must appear as the precursor clauses

4) There is one more step to constructing an elaboration rule. So far in our construction we have ignored the negation (using ¬) of a disjunct (in the original theorem) and we’ve also ignored when a disjunct is not negated. We must take that into account.

The 3 elaboration rules below are now complete and take negation (and non-negation) into account with the 2 different superscripts: A and S

{(α)Is_Substring(β)A, (β) Is_Substring(γ)A} ↣ (α)Is_Substring(γ)A
{(α)Is_Substring(β)A, (α)Is_Substring(γ)S} ↣ (β) Is_Substring(γ)S 
{(β) Is_Substring(γ)A, (α)Is_Substring(γ)S} ↣ (α)Is_Substring(β)S 


5) How to interpret the superscripts

Recall that:
the clauses that appear in the rule’s precursor clauses must match the current sequent contained in the Registry
the single clause appearing as the resultant clause gets inserted into the sequent when the precursor clauses clauses match

In the elaboration rule’s precursor clauses:
Superscript A means the match must occur in the sequent’s Antecedent part
Superscript S means the match must occur in the sequent’s Succedent part

In the elaboration rule’s resultant clause:
Superscript A means insert the clause in the sequent’s Antecedent
Superscript S means insert the clause in the sequent’s Succedent

6) How A and S superscripts are determined

In the elaboration rule’s precursor clauses:
For a negated disjunct, that clause must match in the sequent’s antecedent, so add an A superscript
If not negated disjunct, then the clause must match in the sequent’s succedent, so add a S superscript

In the elaboration rule’s resultant clause:
For a negated disjunct, that clause must be added to the sequent’s succedent, so add a S superscript
If not negated disjunct, then the clause must be added to the sequent’s antecedent, so add an A superscript

Part 4 - The elaboration rules in diagram form

Rule #1: {(α)Is_Substring(β)A, (β) Is_Substring(γ)A} ↣ (α)Is_Substring(γ)A


For Rule #1 to match:
in the Registry there must be a sequent with at least 2 Is_Substring clauses in the antecedent with terms Tm1, Tm2, and Tm3 as indicated in the diagram
α must match Tm1, β must match Tm2, and γ must match Tm3 in the location indicated


Rule #2: {(α)Is_Substring(β)A, (α)Is_Substring(γ)S} ↣ (β) Is_Substring(γ)S


Rule #3: {(β) Is_Substring(γ)A, (α)Is_Substring(γ)S} ↣ (α)Is_Substring(β)S

