# cursedContainsAll
- Found at: /src/java/edu/clemson/rsrg/nProver/utilities/theorems/ElaborationRules.java:128
- Why it exists: There's an odd interaction between VarExp & hashSet that causes VarExps that should, by all known forms of logic, produce the same hash code to produce different hash codes, causing them to be considered different by the hash set. As a result, we had to reimplement containsAll by hand, using equals(), which does work properly

# Visted Lists
- Found at: 
  - /src/java/edu/clemson/rsrg/nProver/utilities/Elaborator.java on lines:
    - 88
    - 143
  - /src/java/edu/clemson/rsrg/nProver/registry/CongruenceClassRegistry.java on lines:
    - 371
    - 434
    - 474
    - 752
    - 779
    - 2187
    - 2440
    - 2542
- Why it exists: It's possible for the registry to become recursive. If you don't stop yourself from following the same path multiple times, you'll get an infinite loop
- These shouldn't exist because the Registry was never intended to allow infinite looping.


