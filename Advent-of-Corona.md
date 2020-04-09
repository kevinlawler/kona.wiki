```
https://adventofcorona.hackersatupc.org
(Solutions have already been published at 
https://www.reddit.com/r/adventofcorona/comments/ )
```

Problem 1, Phase 1
```
f: { a:~0,(1 _ x)>(-1 _ x); b:~1,((1 _ x)-(-1 _ x))!2; c:&(a|b),1; |/(1 _ c)-(-1 _ c) }
f(. (0: "/home/tom/corona/input1") 0)
```
Problem 1, Phase 2
```
f: { a: x[<x]; b: a[&((1 _ a)>(-1 _ a)),1]; ^b[&((1 _ b)-(-1 _ b)),1] }
f(. (0: "/home/tom/corona/input1") 0)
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
