# Understanding TreeWalker.java

Here's a nice PDF presentation of how the TreeWalker works (which I might recommend reading before reading the text below)

[TreeWalkerPDF-1.pdf](https://github.com/user-attachments/files/27499534/TreeWalkerPDF-1.pdf)

## How TreeWalker Walks and Registers
TreeWalker.visit() uses a recursive top-down approach. The psuedo code is:

```
public static void visit(TreeWalkerVisitor visitor, ResolveConceptualElement e) {
    if (e != null) {
        if (!walkOverride(visitor, e)) {
            invokeVisitorMethods(visitor, "pre", e);   // 1. pre on current node

            List<ResolveConceptualElement> children = e.getChildren();
            if (children.size() > 0) {
                // ...
                while (iter.hasNext()) {
                    // ...
                    visit(visitor, nextChild);          // 2. recurse into children
                }
            }

            invokeVisitorMethods(visitor, "post", e);  // 3. post on current node
        }
    }
}
```

This code establishes the tree's post-order traversal. The pattern is: pre current -> recurse into children -> post current. This means for any node, the post method will not run until all of its children have been visited (both their pre and post). This guarantees that by the time we run post on a parent, all of its children have already been post-ed and their accessors are in myArgumentsCache.

This algorithm is not only used for registering VCs, but also for building VCs and building Theorem Exps. We'll focus on registering VCs for the purpose of reducing scope to what we worked on in 2025-26.

Here's a handy diagram I made that hopefully explains how this works:

<img width="680" height="580" alt="treewalker_diagram" src="https://github.com/user-attachments/assets/f4eef2e8-eb94-4772-b3c3-d01127a397d2" />


## TreeWalker.java

TreeWalker.java is a complex implementation of the visitor pattern and is reused for both VC Generation, building VC Expressions (edu/clemson/rsrg/absyn/expressions) to be added to the Registry, and when adding resultant clauses of elaboration rules to the Registry.

TreeWalker.java can be thought of as the orchestrator. Given a TreeWalkerVisitor, the TreeWalker will determine whether to use an overridden method implementation, or the parent's method.

More importantly, TreeWalker will determine the correct walk path for each ResolveConceptualElement. A ResolveConceptualElement can be thought of as the base object. It's RESOLVE's "Object" that all RESOLVE elements inherit from. An Exp object inherits everything that a ResolveConceptualElement has, so that means we can pass in Exps into TreeWalker to walk over.

The walk path can include many sub steps, which include pre, mid and/or post phases. Most commonly, we see pre and post. In the context of registering to the Registry, the pre phase handles labeling and caching (assigning integer labels to expression strings in myExpLabels), while the post phase handles the actual registry calls (registerCluster, makeCongruent, appendToClusterArgList, etc.).

We don't foresee any changes needed in TreeWalker.java any time soon. This is a well-written class with only one public method, and two private methods.

## TreeWalkerVisitor.java

TreeWalkerVisitor.java is an abstract class with all of the various walk, and sub-walk methods needed that any implemented Visitor child needs to implement. This means, if you create a new Exp object that you want TreeWalker to walk over, you should declare your walk methods in this class, then actually implement the methods in the Visitor child.

## TreeWalkerStackVisitor.java

TreeWalkerStackVisitor.java is a child of TreeWalkerVisitor.java, and wraps the base visitor with a LinkedList-based ancestor stack that tracks tree depth during traversal. The preAny()/postAny() methods push and pop the current node, and it exposes getParent(), getAncestor(index), and getAncestorSize(). This is used by AbstractRegisterSequent.java.

Exp objects can be thought of as a tree object that has various levels, including a root level (the ultimate level in which it is the parent of all lower levels), intermediate levels, and the leaf level (the lowest level that has no children).

TreeWalkerStackVisitor.java ensures that we are keeping track of this level and includes a preAny() and postAny() that ensures that the stack object is always being updated with the correct level of the tree. getAncestorSize() is especially important — RegisterAntecedent and RegisterSuccedent use getAncestorSize() == 1 to detect whether an expression is at the root level (i.e., "ultimate"). We don't foresee any changes needed in TreeWalkerStackVisitor.java.

## AbstractRegisterSequent.java

AbstractRegisterSequent.java is the parent to both RegisterAntecedent.java and RegisterSuccedent.java. AbstractRegisterSequent.java includes code that is shared by both Antecedents and Succedents.

In AbstractRegisterSequent.java, we store the Registry, the argument cache of Exps to be registered to a parent operator, and myExpLabels and myMappings.

myExpLabels is a Map<String, Integer> object and myMappings is a List<String> object using the indices of myExpLabels. These objects keep track of the mappings between the literal representations of VCs and TreeNodeLabels in the Registry. These two objects should always be in sync with each other.

We created a resolveArg() function that grabs the class designator for the next argument to be registered. It pulls the value from myArgumentsCache, where it was placed during the child's post-visit via storeInArgumentCache. For ClusterExp objects, it reads the cluster ID directly.

## RegisterAntecedent.java and RegisterSuccedent.java

RegisterAntecedent.java and RegisterSuccedent.java share a similar structure but have meaningful differences beyond just BitSet values.

BitSet conventions: Antecedent classes set bit to 0, succedent classes set bit to 1, and ultimate (root-level) classes set bit to 2.

In postInfixExp has two different implementations, so in the antecedent, makeCongruent() will be called, but in the succedent, = is registered as a cluster via registerCluster(), and the prover checks checkIfProved() afterward. The succedent also handles <= specially by adding it to the succedent reflexive operator set via addOperatorToSuccedentReflexiveOperatorSet(). This is done because when we're registering succedent things, we are adding things to be proving, not adding to our list of knowns. If we know for sure that we're adding a "=" to the succedent, it wouldn't make any sense to be making it congruent to something potentially in the antecedent. 

Both classes have a private registerFunction method with the same logic — check if already registered (no duplicates), register if new, mark as ultimate if at root level, otherwise cache the accessor for use as an argument in higher-level operators — but they differ in which BitSet bits they set (bit 0 vs bit 1).

All three of AbstractRegisterSequent.java, RegisterAntecedent.java, and RegisterSuccedent.java include code that walks over differently structured Exp objects depending on the Exp's structure.

An important distinction between treeNodeLabels and accessors is this:

* myExpLabels and myMappings holds treeNodeLabels (used as input to the registry)
* myArgumentsCache holds class designators/accessors (returned by the registry)

## The Target Invocation Error

A common error message we came across is a "Target invocation error for class: _______" which is a catch-all Exception handler. The actual Java error message and stack trace is typically below and may say something like:

```
Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.remove(Object)" is null at edu.clemson.rsrg.nProver.utilities.treewakers.AbstractRegisterSequent.resolveArg(AbstractRegisterSequent.java:539)
```

This means that we are trying to find a String representation of a VC term in myExpLabels, but it wasn't there. For any "Target invocation error"'s, the actual stack trace should be below (which you should pay attention to), and the Target invocation error can be ignored.