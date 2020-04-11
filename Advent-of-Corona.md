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
Problem 3, Phase 1
```
i: &"I"= m: ,/ 1 _ -1 _ 0: "/home/tom/corona/input3a"
m[i[&i>99]-100]:"X";  m[i[&i<9900]+100]:"X";
m[i[&(i!100)> 0]-1]:"X";  m[i[&(i!100)<99]+1]:"X";
m:100 100#m;  d:100 100 # 0;  deltas:(-1, 0; 1, 0; 0, -1; 0, 1);  q:,12 42;
while[ 0<#q;
       curr:q[0];  q:1 _ q;  dist:d[curr[0];curr[1]];  val:m[curr[0];curr[1]];
       if[ val="C"; \ dist ];
       i:0;  do[ 4;  n:curr+deltas[i];  i+:1; 
                 if[ (n[0]>-1) & (n[0]<100) & (n[1]>-1) & (n[1]<100);
                     if[ (~m[n[0];n[1]]="X") & (d[n[0];n[1]]=0);
                         d[n[0];n[1]]:dist+1;  q:q,,n; ] ] ] ]
```
Problem 3, Phase 2
```
i: &"I"= m: ,/ 1 _ -1 _ 0: "/home/tom/corona/input3b"
m[i[&i>99]-100]:"X";  m[i[&i<9900]+100]:"X";
m[i[&(i!100)> 0]-1]:"X";  m[i[&(i!100)<99]+1]:"X";
m:100 100#m;  jumps:(-3 0;3 0;0 -3;0 3);
d:100 100 # 0;  deltas:(-1, 0; 1, 0; 0, -1; 0, 1);  q:,43 32;
while[ 0<#q;
       curr:q[0]; q:1 _ q;  dist:d[curr[0];curr[1]];  val:m[curr[0];curr[1]];
       if[ val="H"; \ dist ];  i:0;
       next:deltas; if[val _in "DULR"; next:deltas,,jumps[(&"DULR"=val)[0]]; ];
       do[ #next;
           n:curr+next[i]; 
           if[ (n[0]>-1) & (n[0]<100) & (n[1]>-1) & (n[1]<100);
               if[ (~m[n[0];n[1]]="X") & (d[n[0];n[1]]=0);
                   d[n[0];n[1]]:dist+1;  q:q,,n; ] ]
           i+:1; ] ]
```     

