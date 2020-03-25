`https://adventofcorona.hackersatupc.org`

Problem 1, Phase 1
```
f: { a: ~0,(1 _ x)>(-1 _ x)
     b: ~1,((1 _ x)-(-1 _ x))!2
     c: &(a|b),1
     |/(1 _ c)-(-1 _ c) }
f(. (0: "/home/tom/kona/input") 0)
```
Problem 1, Phase 2
```
g: { a: x[<x]
     b: a[&((1 _ a)>(-1 _ a)),1]
     ^b[&((1 _ b)-(-1 _ b)),1] }
g(. (0: "/home/tom/kona/input") 0)
```
Problem 2, Phase 1
```
  f: { a:(0 0 1 0;0 1 0 0;1 0 0 0); b:(3 4#x)-a; b[&~-1 _in' b[;0 1 2]] }  
  s: { x:x[<x]; i:,/1#'=x[;0 1 2]; x[i;3]:+/'x[=x[;0 1 2];3]; x[i] }
  r: { do[30; x:s[,/f'x]]; x }              
  r[,10 10 10 1]
```