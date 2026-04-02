This is a list of RegistryCI Commands to register known VCs

**Note**: Be sure to click enter once after pasting in a RegistryCI script for the CI to process all of your commands.

|- (S = (Reverse(Empty_String) o S))
```
RVS S
RVS Empty_String
A 2
RFS Reverse
A 3
A 1
RFS o
A 4
A 1
U
RES
D
ELAB
```

(S'' = (<Next_Entry''> o S')) |- ((1 + |S'|) <= |S''|)

```
NU
RVS Spp
RVS Sp
RVS NextEntry

A 3
RFS <_>

A 4
A 2
RFS o

U
A 1
A 5
RE

NU
RVS 1

A 2
RFS |_|

A 7
A 6
RFS +

A 1
RFS |_|

U
A 9
A 8
RLES
```


(S'' = (<Next_Entry''> o S')), (S = (Reverse(Temp'') o S'')) |- (S = (Reverse((<Next_Entry''> o Temp'')) o S'))

```
RV Next_Entry
RV Spp
RV Sp
RV S
RV Temp
A 1
RV <_>
A 6
A 3
RF o
A 5
RF Reverse
A 8
A 2
RF o
A 2
A 7
RE
A 4
A 9
RE
NU
A 6
A 5
RFS o
A 10
RFS Reverse
A 11
A 3
RFS o
U
A 4
A 12
RES
```

<img width="613" height="374" alt="Screenshot 2026-03-19 at 5 32 14 PM" src="https://github.com/user-attachments/assets/f77f8a57-18ea-492d-946a-f2e2f406b98f" />

```
RV a
RV b
A 2
A 1
RF +
D
RV 9
A 1
A 4
RF *
D
A 5
A 3
U
RF <=
NU
D
RV 8
A 7
A 3
RE
D
A 5
A 7
U
RLES
```

(1 <= |S''|), (S = (Reverse(Temp'') o S'')), (1 <= Max_Depth), (|S| <= Max_Depth) |- ((1 + |Temp''|) <= Max_Depth)

```

RV 1
RV Max_Depth
RV Spp
RV S
RV Temp

NU
A 3
RF |_|

U
A 1
A 6
RF <=

U
A 1
A 2
RF <=

U
A 4
A 2
RF <=

NU
A 5
RF |_|

NU
A 1
A 10
RF +

U
A 11
A 2
RFS <=

NU
A 5
RF Reverse

NU
A 13
A 3
RF o

U
A 4
A 14
RE
```
