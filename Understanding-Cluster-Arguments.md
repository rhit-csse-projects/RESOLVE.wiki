Cluster Arguments are an important part of how the Congruence Class Registry. They exist as a separate structure to the four-tiered organization of Classes, Clusters, Stands and Varieties.

On first read, section 10.2.5 entitled Cluster Argument Array might seem complicated, but creating Cluster Argument Arrays can be thought as straightforward. Below is Figure 10.8 from Nicky's PhD dissertation as an overview of the Cluster Argument structure.

<img width="881" height="568" alt="Screenshot 2026-04-29 at 12 32 24 PM" src="https://github.com/user-attachments/assets/4ab9e9e9-6ac0-4dc9-b1eb-6f5e584e99a1" />

Figure 4.5 from Nicky's PhD dissertation shows the "+" operator being registered, with arguments (a, b). However, the register sees these arguments as <1, 2>. The 1 and 2 refer to the class designators of a and b respectively.

<img width="613" height="363" alt="Screenshot 2026-04-29 at 12 36 08 PM" src="https://github.com/user-attachments/assets/4113e0d6-f28b-4ee5-b48e-655f1e38507e" />


The three linked structures are:

Vertical (nextClusterArg / prevClusterArg): These are the parent and child links respectively. So, for a single array, the first argument would be level 1, the second level would be level 2, etc. 

Horizontal (alternativeArg): These are siblings. When multiple different arguments appear at the same level under the same parent, they're chained via alternativeArgs, sorted descending by ccNumber.

Cross-Branch Horizontal (nexIndexWithSameCCInSameLevel): This links all occurrences of the same congruence class at the same depth level, across different branches. These links are used by makeCongruent for efficient updates during class merging.

`createClusterArgumentArray` may be one of the most important functions in Congruence Class Registry. This ensures that all newly registered clusters have proper properties as they relate to all other clusters and congruence classes. This function could use some refactoring with all of its duplicate code and its function length.

According to the function, there are four main paths to take

* Path 1: Variables and Constants -- 
* Path 2: clusterArgumentArray[index].getNextClusterArg() == 0 (No child)
                        && clusterArgumentArray[index].getCcNumber() != lastCCDesignator (No cc match)
* Path 3: clusterArgumentArray[index].getNextClusterArg() == 0 (No child)
                        && clusterArgumentArray[index].getCcNumber() == lastCCDesignator (cc match)
* Path 4: clusterArgumentArray[index].getNextClusterArg() != 0 (has child)
                        && clusterArgumentArray[index].getCcNumber() == lastCCDesignator (cc match)
* Path 5: clusterArgumentArray[index].getNextClusterArg() != 0 (has child) 
                        && clusterArgumentArray[index].getCcNumber() != lastCCDesignator (no cc match)

(to be continued)
