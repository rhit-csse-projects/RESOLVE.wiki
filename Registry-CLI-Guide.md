Note: This is using 18-create-command-interpreter branch

### Commands: 
```
R <symbol>: Build, or add node to CC
A <id>: CC with <id> will be queued for next R 
M <id> <id>: Makes CCs of both ids congruent 
D: Displays state of the world
?: Help command, shows all commands
? <symbol>: Shows if a symbol exists in any node 
Q: Quits the process
```
How the RegistryCI uses CongruenceClassRegistry.java
```
R <symbol>: calls registerCluster()
A <id>: calls appendToClusterArgList() 
M <id> <id>: Calls makeCongruent()
D: calls displayCongruence()
? <symbol>: calls makeCongruent() 
```
Example of using RegistryCI
```
> R x
Designator: 1
> R y
Designator: 2
> A 2
Added to argument list
> R g
Designator: 3
> A 3
Added to argument list
> A 1
Added to argument list
> R f
Designator: 4
> R z
Designator: 5
> A 5
Added to argument list
> R h
Designator: 6
> D
CC1 -> x 
CC2 -> y 
CC3 -> g CC2
CC4 -> f CC1, CC3
CC5 -> z 
CC6 -> h CC5
> M 4 6
Designator: 7
> D
CC1 -> x 
CC2 -> y 
CC3 -> g CC2
CC4 -> f CC1, CC3 | h CC5
CC5 -> z 
CC6 -> f CC1, CC3 | h CC5
```

So Before `M 4 6`
```
CC3 = g(y)
CC4 = f(x, g(y))
CC6 = h(z)
```
Then, after `M 4 6`
```
f(x, g(y)) = h(z)
```

### Copy and Paste Script:
```
R x
R y
A 2
R g
A 3
A 1
R f
R z
A 5
R h
A 6
A 4
R =
D
```
Click enter one more time, and the `D` command should show this:
```
CC1 -> x
CC2 -> y
CC3 -> g CC2
CC4 -> f CC1, CC3
CC5 -> z
CC6 -> h CC5
CC7 -> = CC4, CC6
```


