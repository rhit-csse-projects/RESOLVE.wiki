# Understanding the Congruence Class Registry
The congruence class registry is a complex tree-like data structure outlined in Nicky's PhD dissertation. Its purpose is to keep track of all things that we know to be equal, and to handle storing combinations of various expressions efficiently.

## Basic Structure
The most important structures within the registry are the Congruence Class and the Cluster. A Congruence Class is simply a group of clusters that are known to be equal to each other. The registry will merge clusters as needed when makeCongruent is called. A Cluster acts kind of like a node in a tree, containing an operator and a list of arguments for that operator (children in the tree). The twist is that each argument in a Cluster is a Congruence Class so that known-equal expressions can be mixed and matched to try and make something prove.
<img alt="registryObjects" src="https://github.com/user-attachments/assets/3cd0d627-aa04-4689-b3ac-c2430c8a53c1" />

The following diagram is an example of how the registry might look after the equations `b+a=c+13` and `c=|a|` are entered into it. Note that constants and variables are simply stored in a cluster that has no arguments.
<img alt="registryExample" src="https://github.com/user-attachments/assets/79883fdc-4d0c-481e-aada-e61cd90033a2" />

Since each cluster argument is a congruence class, the registry can automatically rewrite `b+a=c+13` as `b+a=|a|+13`. To prove a VC, the elaborator begins to add theorems to the registry. Hopefully, enough elaboration rules will be added for the registry to rewrite the givens and the resultant to match each other. If this occurs, the registry iternally changes its state to proved.

## Search Operations
In order for the elaborator to add an elaboration rule to the registry, it must search the registry for the rule's precursor. The registry maintains two structures to make searching more efficient: Varieties and Stands

### Stands
A Stand is a structure that exists within a Congruence Class, and contains a set of Clusters with a given operator. In previous versions of the code, these were called Plantations. Stands are automatically created by the registry, so all clusters will belong to a stand. A given Cluster can only belong to one stand. A given Congruence Class can contain multiple Stands.

### Varieties
A Variety is a structure that exists outside of any Congruence Class. Like a stand, a Variety is tied to a given operator and contains all Congruence Classes who have a Stand with that operator. A given Congruence Class can belong to multiple Varieties. Exactly one Variety exists for any given operator.

### Searching Example
Suppose you wanted to determine if a + (b - c) exists in the registry.
- Loop through each CC in + Variety
- Loop through Clusters in + Stand
- Get the "a" Stand for the CC in the first argument
     - If stand exists, then this leg of the tree is done
- Loop through "-" Stand for the CC in the second argument
- Get "b" Stand for the CC in the fist argument
     - If stand exists, then this side of the tree is done
- Get "c" Stand for the CC in the second argument
     - If stand exists, then this side of the tree is done

## Fake Pointers
All clusters and congruence classes in the registry are stored in a giant array. Indices in this array are used throughout the registry as a kind of simulated pointer. We are not entirely sure why it was implemented in this way. A stand is essentially a linked-list of clusters, where each cluster contains the array index of the next. A clusters arguments are the array indices of the relevant congruence classes in the CC array. Whenever you come across one of the array indices in the code, the easiest thing to do is pretend the array doesn't exist, and think of it like a pointer.

## Advanced CCR structures 

Here is an image of all of the CCR's structures. It should be noted that Plantations are now renamed to Stands in the codebase. Additionally, if you'd like to read more about Cluster Arguments, we have [another page](https://github.com/rhit-csse-projects/RESOLVE/wiki/Understanding-Cluster-Arguments) on cluster arguments specifically.

<img width="1853" alt="image" src="https://github.com/user-attachments/assets/064830ee-b2b5-4f7b-b62a-be1b4f96bf4c" />
