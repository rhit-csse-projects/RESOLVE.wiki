This is a list of RegistryCI Commands to register known VCs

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

<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-df22d4f8-7fff-03a4-7ed7-2427d2cb29be">
RV aRV bA 2A 1RF +D
--
RV 9A 1A 4RF *D
A 5A 3URF <=NUD
RV 8A 7A 3RED
A 5A 7URLES

</div>