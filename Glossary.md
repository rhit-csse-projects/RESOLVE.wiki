
# Glossary
Updated: 5/7/2026. Terminology will be the same (most likely) but code implementation may change in the future
## Congruence Class Registry

The central component of the Prover that stores sequent VCs and performs the manipulations necessary to establish their correctness.

See also: [Understanding the Registry](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-the-Registry)

**Code:** `edu.clemson.rsrg.nProver.registry.CongruenceClassRegistry`

- Initialized with capacity parameters for classes, clusters, arguments, and labels  
- Contains five core arrays:  
  - `congruenceClassArray[]`  
  - `clusterArray[]`  
  - `standArray[]`  
  - `varietyArray[]`  
  - `clusterArgumentArray[]`  
- Tracks proof status via `isProved` flag, checked by `checkIfProved()`  
- Instantiated in `GeneralPurposeProver.java` as:  
  ```java
  new CongruenceClassRegistry(1000, 1000, 1000, 1000)
  ```  
- Constructor arguments are the sizes of the various internal arrays
- Interactive CLI for manual testing: `edu.clemson.rsrg.nProver.registryCI.RegistryCI`

---

## Congruence Class

A collection of terms or trees in the registry that are known to be mathematically equal.

**Code:** `edu.clemson.rsrg.nProver.registry.CongruenceClass`

**Fields:**

- `firstStand` — pointer to first `Stand` in this class  
- `classTag` — unique identifier  
- `dominantCClass` — union-find representative (points to self initially; updated on merge)  
- `classAttribute` — `BitSet` with 3 bits:  
  - bit 0 = antecedent  
  - bit 1 = succedent  
  - bit 2 = ultimate  
  - When all 3 bits are set → proved  
- `argStringOccPos[10]` — FASOP (First Arg String Occurrence Position) tracking where this class appears in `clusterArgumentArray` at each level  
- `lastArgStringPosition` — deepest level this class appears in arguments  

**Storage & Counters:**

- Stored in: `congruenceClassArray[]` indexed by designator  
- Counter: `topCongruenceClassDesignator`

---

## Congruence Cluster

The finest level of refinement in the registry. A subclass that groups all trees within a congruence class that share:
- The same root node label  
- The same argument classes  

**Code:** `edu.clemson.rsrg.nProver.registry.CongruenceCluster`

**Fields:**

- `treeNodeLabel` — integer label for the root operator/symbol  
- `indexToArgumentList` — points into `clusterArgumentArray[]`  
- `indexToCongruenceClass` — parent class  
- `tag` — unique cluster identifier  
- `nextStandCluster` / `previousStandCluster` — doubly-linked list within a stand  
- `dominantCluster` — union-find pointer (initially self)  
- `nextWithSameArg` — links clusters sharing identical argument strings  

**Storage & Counters:**

- Stored in: `clusterArray[]` indexed by designator  
- Counter: `topCongruenceClusterDesignator`  
- Created via: `registerCluster()`

---

## Stand

A mid-level organization that groups all clusters within a specific congruence class that share the same root node label.


**Code:** `edu.clemson.rsrg.nProver.registry.Stand`

**Fields:**

- `treeNodeLabel` — shared root node label  
- `firstStandCluster` — pointer to first cluster  
- `standTag` — unique identifier (equals index in `standArray`)  
- `nextCCStand` — next stand in same congruence class  
- `nextVrtyStand` / `prvVrtyStand` — doubly-linked list across classes in a variety  

**Storage & Counters:**

- Stored in: `standArray[]`  
- Counter: `indexForStandArray`

**Key Operations:**

- `advanceClusterAccessor()`  
- `isStandMaximal()`  
- `joinClustersOnSameRootNodeStand()`  
- `standJoinCase_01()`  
- `standJoinCase_02()`

---

## Variety

The highest level of registry organization. It contains an ordered list of all congruence classes that have at least one tree with a specific root node label.

**Code:** `edu.clemson.rsrg.nProver.registry.VarietyList`

**Fields:**

- `firstStand` — first stand in linked list  
- `varietyTagIndex` — unique identifier  

**Storage:**

- Stored in: `varietyArray[]` indexed directly by tree node label  

**Registry Operations:**

- `addInVarietyListArray()`  
- `removeClassFromVarietyList()`  
- `advanceCClassAccessor()`  
- `isVarietyMaximal()`  
- `firstCCAccessorForTreeNodeLabel()`

---

## Designator (Class / Cluster)

A unique internal identifier assigned by the registry to map and reference a specific congruence class or cluster.


- Class designators → `topCongruenceClassDesignator`  
- Cluster designators → `topCongruenceClusterDesignator`  
- Stand designators → `indexForStandArray`  
- Index `0` reserved for sentinel objects  

---

## Accessor (Class / Cluster)

A handle exported to the client that allows interaction with registered classes and clusters without exposing internal designators.

- In current implementation, accessors equal designators  
- Class accessor returned by: `registerCluster()`, `getAccessorFor()`  
- Union-find resolution: `getTheUltimateDominantClass()`  
- Client-facing operations:  
  - `areCongruent()`  
  - `makeCongruent()`  
  - `updateClassAttributes()`  
  - `advanceCClassAccessor()`  
  - `isVarietyMaximal()`

---

# Logic and Proof Terms

## Sequent VC (Verification Condition)

A proof obligation consisting of:

- Antecedents  
- Succedents  

**Code:**

- VCs from `VCGenerator`  
- Stored as `VerificationCondition` containing a `Sequent`  
- `Sequent` provides: `getAntecedents()`, `getConcequents()`  
- Processed in `GeneralPurposeProver.proveVCs()`

---

## Antecedent ("A")

A set of positive ground clauses representing the assumptions in a sequent.

**Code:** `edu.clemson.rsrg.nProver.utilities.treewalkers.RegisterAntecedent`

- Extends `AbstractRegisterSequent`  
- `=` operator: calls `makeCongruent(lhs, rhs)`  
- Other operators: register cluster  
- If ultimate → set bits 0 (antecedent) and 2 (ultimate)  
- Top-level `false` skipped  

---

## Succedent ("S")

A set of positive ground clauses representing the goals to be proven.

**Code:** `edu.clemson.rsrg.nProver.utilities.treewalkers.RegisterSuccedent`

- Extends `AbstractRegisterSequent`  
- Root `=` or `<=`: reflexive operator handling  
- Sets bits 1 (succedent) and 2 (ultimate)  
- Nested operators: registered normally  
- Top-level `true` skipped  
See also: [Understanding TreeWalker.java](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-TreeWalker.java)
---

## Attribute BitSet & Proof Detection

Each `CongruenceClass` has 3-bit `classAttribute`:

- Bit 0 = antecedent  
- Bit 1 = succedent  
- Bit 2 = ultimate  

Proof occurs when all 3 bits set.

Checked in: `isSequentVCProvedByAttributes()`

Additional proof paths:

- Reflexive bingo test  
- Attribute merge via `mergeAttribute()`  

---

## Universally Disjunctive Form (UDF)

A theorem format where:

All quantifiers appear at the front
Followed by a disjunction of positive or negative predicate clauses

**Status:** Not yet implemented. 

---

## Atomic Sequent

A sequent consisting only of ground terms with no logical operators (e.g., and, or) and no quantifiers

- Leaf nodes → empty argument lists  
- Stored via `storeInArgumentCache()`  
- Compound terms use `appendToClusterArgList()`

---

# Elaboration and Matching

See also: [Understanding the Elaborator](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-the-Elaborator)


## Elaboration Rule

Generated from a theorem.
It consists of:

- Precursor clauses (conditions)
- Resultant clause (conclusion)

**Code:** `edu.clemson.rsrg.nProver.utilities.theorems.ElaborationRule`

Fields:

- `myPrecursorClauses`  
- `myResultantClause`  
- `fromAntecendent`  
- `mySourceTheoremName`  
- `mySourceModuleName`  

Created in: `edu.clemson.rsrg.nProver.utilities.theorems.ElaborationRules`

---

## Precursor Clause

A condition in an elaboration rule that must match the registry’s current state before the rule can trigger.

- Stored in `myPrecursorClauses`  
- Matched in `GeneralPurposeProver.elaborate()`  
- Uses `ccMatchesExpression()`

---

## Resultant Clause

The fact or equality added to the registry once all precursor clauses of an elaboration rule have been satisfied.

- Stored in `myResultantClause`  
- Not yet fully applied to registry  yet

---

## Counter-Matching

Top-down tree walking in `ccMatchesExpression()` used to find instances of precursor clauses in the registry in order to trigger an elaboration rule.:

- Navigates: varieties → classes → stands → clusters → arguments  
- also WIP

---

## Contiguous Instantiation Strategy

A triggerless theorem instantiation method that:

- Selects ground terms systematically
- Avoids branching the target sequent into multiple premises

**Status:** Not yet implemented.

---

## Determinate Case

An elaboration rule where all variables in the resultant clause are a subset of the variables already identified in the matched precursor clauses.

**Code:** `ElaborationRules.isDeterministic()`

- Uses `collectVariables()`  
- Only deterministic rules retained  

---

## Skeleton Fragment

A structural decomposition of a precursor tree (with variables replaced by empty trees) used as a tag to quickly determine whether a cluster may match.

**Status:** Not yet implemented.

---

# Expression Labeling

**Code:** `edu.clemson.rsrg.nProver.utilities.treewalkers.AbstractRegisterSequent`

- `myExpLabels` → `Map<String, Integer>`  
- `myMappings` → inverse mapping  
- Reserved labels:  
  - `OP_LESS_THAN_OR_EQUALS = 1`  
  - `OP_EQUALS = 2`  
- Custom labels start at 3  

---

# Cluster Argument Array

Shared structure storing arguments efficiently.

See also: [Understanding Cluster Arguments](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-Cluster-Arguments)

**Code:** `edu.clemson.rsrg.nProver.registry.ClusterArgument`

Fields:

- `nextClusterArg`  
- `prevClusterArg`  
- `ccNumber`  
- `nexIndexWithSameCCInSameLevel`  
- `clusterNumber`  
- `alternativeArg`  

Stored in: `clusterArgumentArray[]` starting at `START_ARG_INDEX = 2`

Built by: `createClusterArgumentArray()`

Updated by:

- `updateClusterArgumentAfterMerging()`  
- `mergeSuffixTo()`  
- `reArrangeArguments()`

---

# Theorem Store

Pre-loads relevant theorems for a VC.

**Code:** `edu.clemson.rsrg.nProver.utilities.theorems.TheoremStore`

- Queries `ModuleScope` for `TheoremEntry`  
- Indexed by operator strings  
- `getRelevantTheorems(antecedent, consequent)`  
- Used in `GeneralPurposeProver.proveVCs()`
````
