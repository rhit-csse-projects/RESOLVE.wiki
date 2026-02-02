If you are curious on what that mysterious BitSet that appears in Congruence Class Registry is, here are some hints: 

Here's a snippet from ⁨⁨⁨⁨`RegisterAntecedent.java`⁩⁩⁩⁩
⁨⁨⁨⁨```
           // if exp is ultimate i.e., at root
            if (super.getAncestorSize() == 1) {
                BitSet attb = new BitSet();
                attb.set(0);// set the class antecedent
                attb.set(2);// set the class ultimate
            }
```⁩⁩⁩⁩

And here's a snippet from ⁨⁨⁨⁨`RegisterSuccedent`⁩⁩⁩⁩
⁨⁨⁨⁨```
/ if exp is ultimate i.e., at root
            if (super.getAncestorSize() == 1) {
                BitSet attb = new BitSet();
                attb.set(1); // succedent
                attb.set(2); // ultimate
                myRegistry.updateClassAttributes(accessor, attb);
            }
```⁩⁩⁩⁩

So, all together that would mean that the BitSet is actually a indexed vector of bits where:

Index 0 corresponds to isAntecedent
Index 1 corresponds to isSuccedent
Index 2 corresponds to isRoot (aka ultimate) 

This called the "attribute" of each Congruence Class in the comments of Congruence Class Registry

So, that's why there is this function: 
⁨⁨⁨⁨```
private boolean isSequentVCProvedByAttributes(BitSet bitSetIn) {
        // the number of 1's is 3 when all three bits are set.
        if (bitSetIn.cardinality() == 3) {
            return true;
        }
        return false;
    }
```⁩⁩⁩⁩

That means that if a congruence class is both an antecedent, a succedent, and is at the root level, then it's proved!