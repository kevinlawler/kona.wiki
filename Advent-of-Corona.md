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
f: { a: x[<x]
     b: a[&((1 _ a)>(-1 _ a)),1]
     ^b[&((1 _ b)-(-1 _ b)),1] }
f(. (0: "/home/tom/kona/input") 0)
```
Problem 2, Phase 1
```
f: { a:(0 0 1 0;0 1 0 0;1 0 0 0); b:(3 4#x)-a; b[&~-1 _in' b[;!3]] }  
s: { x:x[<x]; i:,/1#'=x[;!3]; x[i;3]:+/'x[=x[;!3];3]; x[i] }
r: { do[30; x:s[,/f'x]]; x }              
r[,10 10 10 1]
```
Problem 2, Phase 2
```
f: { a:(0 0 0 0 1 0 0;0 0 0 1 0 0 0;0 0 1 0 0 0 0;0 1 0 0 0 0 0;1 0 0 0 0 0 0)
     b:(5 7#x)-a; b[&~-1 _in' b[;!5]] }
j: { x[;5]: x[;5]+ _ x[;6]%1000000000; x[;6]: x[;6] ! 1000000000; x }
s: { x:j[x[<x]]; i:,/1#'=x[;!5]; x[i;5 6]:+/'x[=x[;!5];5 6]; x[i] }
r: { do[25; x:s[,/f'x]]; x }
r[,5 5 5 5 5 0 1]
```
Problem 3, Phase 1
```
Locations of Vaccines ... for shortest path

  101+&"C"=,/  -1 _ 1 _ 0: "/home/tom/kona/map"
386 2510 2794 3135 6396 6619 6968 6992 7980 8327 8553
```
Problem 3, Phase 2
```
Locations of Home, Up, Down, Left, Right ... for shortest path

  101+&"H"=,/  -1 _ 1 _ 0: "/home/tom/kona/map2"
389 2513 2797 3138 6399 6622 6971 6995 7983 8330 8556
  
  101+&"U"=,/  -1 _ 1 _ 0: "/home/tom/kona/map2"
3845 5245 6580 7925
  
  101+&"D"=,/  -1 _ 1 _ 0: "/home/tom/kona/map2"
2832 3366 3449 3455 4735 6871 7550
  
  101+&"L"=,/  -1 _ 1 _ 0: "/home/tom/kona/map2"
3067 3542 4333 5544 6031 6271 8052
  
  101+&"R"=,/  -1 _ 1 _ 0: "/home/tom/kona/map2"
2917 2935 3937 6323 7382 7751
```