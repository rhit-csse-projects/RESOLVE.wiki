`TreeWalker.java` is a complex implementation of the [visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern) and is reused for both VC Generation, building VC Expressions (edu/clemson/rsrg/absyn/expressions) to be added to the Registry, and when adding resultant clauses of elaboration rules to the Registry. 

`TreeWalker.java` can be though as the orchestrater. Given a TreeWalkerVisitor, the TreewWalker will determine whether to use an overridden method implementation, or the parent's method. 

More importantly, TreeWalker will determine the correct `walk` path for each `ResolveConceptualElement`. A `ResolveConceptualElement` can be thought as the base object. It's the RESOLVE's "Object" that all RESOLVE elements inherent. An `Exp` object inherits everything that a `ResolveConceptualElement`, so that means we can pass in `Exp`'s into TreeWalker to walk over. 

The `walk` path can include many sub steps, with include `pre`, `mid` and/or `post` phases. Most commonly, we see `pre` and `post`. In the context of registering to the Registry, we treat `pre` and `post` as pre-adding to the Registry, and post-adding to the Registry. 

We don't foresee any changes need in `TreeWalker.java` any time soon. This is well-written class with only one public method, and two private methods.

`TreeWalkerVisitor.java` is an abstract class with all of the various walk, and sub-walk methods needed in any implemented Visitor child needs to implement. This means, if you create a new Exp object that you want TreeWalker to walk over, you should declare your walk methods in this class, then actually implement the methods in the Visitor child.

`TreeWalkerStackVisitor.java` is a child of `TreeWalkerVisitor.java`, and just creates a stack implementation of the `TreeWalkerVisitor.java`. This is used by `AbstractRegisterSequent.java`.

`Exp` objects can be thought as a tree object that has various levels, including a root level (the ultimate level in which it is the parent of all lower levels), intermediate levels, and the leaf level (the lowest level that has no children). 

`TreeWalkerStackVisitor.java` ensures that we are keeping track of this level and includes a `preAny()` and `postAny()` that ensures that the stack object is always being updated with the correct level of the tree. We don't foresee any changes needed in `TreeWalkerStackVisitor.java`

`AbstractRegisterSequent.java` is the parent to both `RegisterAntecedent.java` and `RegisterSuccedent.java`. `AbstractRegisterSequent.java` includes code that are shared by both Antecedents and Succedents. 

In `AbstractRegisterSequent.java`, we store the Registry, the argument cache of Exps to be registered to a parent operator, and `myExpLabels` and `myMappings`.

`ExpLabels` and `myMappings` are a Map object and `myMappings` is a List object using the indices of `myExpLabels`. These objects keep track of the mappings between the literal representations of VCs and TreeNodeLabels in the Registry. These two objects should always be in sync with each other.

`RegisterAntecedent.java` and `RegisterSuccedent.java` for the most part have identical code, but Succedents have special BitSet properties that allow us to distinguish Antecedent VCs from Antecedent VCs. 

All three of `AbstractRegisterSequent.java`, `RegisterAntecedent.java`, and `RegisterSuccedent.java` include code that walks over differently structured `Exp` objects depending on the `Exp`'s structure. 

We added a `ClusterExp` object that includes Cluster indexes rather than a String Representation in `myExpLabels` and `myMappings`. We created a `resolveArg()` function that is able to correctly grab the Registry's treeNodeLabel for the next Arg to be registered. 

A common error message we came across is a "Target invocation error for class: _______" which is a catch-all Exception handler. The actual Java error message and stack trace is typically below is may say something like: 

" Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.remove(Object)" is null
	at edu.clemson.rsrg.nProver.utilities.treewakers.AbstractRegisterSequent.resolveArg(AbstractRegisterSequent.java:539)"

This means that we are trying to find a String representation of a VC term in `myExpLabels`, but it wasn't there. For any "Target invocation error"'s, the actual stack trace should be below, and the Target invocation error can be ignored.