# Core Registry Concepts

## Congruence Class Registry
The central component of Uni-Prover that stores sequent VCs and performs the manipulations necessary to establish their correctness.

## Congruence Class
A collection of terms or trees in the registry that are known to be mathematically equal.

## Congruence Cluster
The finest level of refinement in the registry. A subclass that groups all trees within a congruence class that share:
- The same root node label  
- The same argument classes  

## Stand
A mid-level organization that groups all clusters within a specific congruence class that share the same root node label.

## Variety
The highest level of registry organization. It contains an ordered list of all congruence classes that have at least one tree with a specific root node label.

## Designator (Class / Cluster)
A unique internal identifier assigned by the registry to map and reference a specific congruence class or cluster.

## Accessor (Class / Cluster)
A handle exported to the client that allows interaction with registered classes and clusters without exposing internal designators.

---

# Logic and Proof Terms

## Sequent VC (Verification Condition)
A proof obligation represented as a logical statement consisting of:
- **Antecedents** (givens)
- **Succedents** (goals)

## Antecedent ("A")
A set of positive ground clauses representing the assumptions in a sequent.

## Succedent ("S")
A set of positive ground clauses representing the goals to be proven.

## Universally Disjunctive Form (UDF)
A theorem format where:
- All quantifiers appear at the front  
- Followed by a disjunction of positive or negative predicate clauses  

## Atomic Sequent
A sequent consisting only of ground terms with:
- No logical operators (e.g., `and`, `or`)  
- No quantifiers  

---

# Elaboration and Matching

## Elaboration Rule
A rule automatically generated from a UDF theorem. It consists of:
- **Precursor clauses** (conditions)
- **Resultant clause** (conclusion)

## Precursor Clause
A condition in an elaboration rule that must match the registry’s current state before the rule can trigger.

## Resultant Clause
The fact or equality added to the registry once all precursor clauses of an elaboration rule have been satisfied.

## Counter-Matching
A top-down tree-walking process used to find instances of precursor clauses in the registry in order to trigger an elaboration rule.

## Contiguous Instantiation Strategy
A triggerless theorem instantiation method that:
- Selects ground terms systematically  
- Avoids branching the target sequent into multiple premises  

## Determinate Case
An elaboration rule where all variables in the resultant clause are a subset of the variables already identified in the matched precursor clauses.

## Skeleton Fragment
A structural decomposition of a precursor tree (with variables replaced by empty trees) used as a tag to quickly determine whether a cluster may match.
