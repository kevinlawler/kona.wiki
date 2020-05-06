```
https://adventofcorona.hackersatupc.org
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
r[,10 10 10 1] 0 3

```
Problem 2, Phase 2
```
f: { a:(0 0 0 0 1 0 0;0 0 0 1 0 0 0;0 0 1 0 0 0 0;0 1 0 0 0 0 0;1 0 0 0 0 0 0)
     b:(5 7#x)-a; b[&~-1 _in' b[;!5]] }
j: { x[;5]: x[;5]+ _ x[;6]%1000000000; x[;6]: x[;6] ! 1000000000; x }
s: { x:j[x[<x]]; i:,/1#'=x[;!5]; x[i;5 6]:+/'x[=x[;!5];5 6]; x[i] }
r: { do[25; x:s[,/f'x]]; x }
. ,/ $ r[,5 5 5 5 5 0 1][0;5 6]

```
Problem 3, Phase 1
```
i: &"I"= m: ,/ 1 _ -1 _ 0: "/home/tom/corona/input3a"
m[i[&i>99]-100]:"X";  m[i[&i<9900]+100]:"X";
m[i[&(i!100)> 0]-1]:"X";  m[i[&(i!100)<99]+1]:"X";  m:100 100#m;
d:100 100 # 0;  deltas:(-1 0;1 0;0 -1;0 1);  q:,12 42;
while[ 0<#q;
       curr:q[0];  q:1 _ q;  dist:d[curr[0];curr[1]];  val:m[curr[0];curr[1]];
       if[ val="C"; \ dist ];  i:0;
       do[ 4;  n:curr+deltas[i];  i+:1; 
           if[ (n[0]>-1) & (n[0]<100) & (n[1]>-1) & (n[1]<100);
               if[ (~m[n[0];n[1]]="X") & (d[n[0];n[1]]=0);
                   d[n[0];n[1]]:dist+1;  q:q,,n; ] ] ] ]

```
Problem 3, Phase 2
```
i: &"I"= m: ,/ 1 _ -1 _ 0: "/home/tom/corona/input3b"
m[i[&i>99]-100]:"X";  m[i[&i<9900]+100]:"X";
m[i[&(i!100)> 0]-1]:"X";  m[i[&(i!100)<99]+1]:"X";  m:100 100#m;
d:100 100 # 0;  jumps:(-3 0;3 0;0 -3;0 3);  q:,43 32;
while[ 0<#q;
       curr:q[0];  q:1 _ q;  dist:d[curr[0];curr[1]];  val:m[curr[0];curr[1]];
       if[ val="H"; \ dist ];
       deltas:(-1 0;1 0;0 -1;0 1),jumps[&"DULR"=val];  i:0;
       do[ #deltas;  n:curr+deltas[i];  i+:1; 
           if[ (n[0]>-1) & (n[0]<100) & (n[1]>-1) & (n[1]<100);
               if[ (~m[n[0];n[1]]="X") & (d[n[0];n[1]]=0);
                   d[n[0];n[1]]:dist+1;  q:q,,n; ] ] ] ]

```     
Problem 4
```
Cipher Text
VVVQBRCAAQKACMASCUI,KMAWAMOCYI

Key
CORONAONAISNOTAJOKESTAYATHOME
```
Problem 5a
```  
n: . (1 _ 0: "/home/tom/corona/input4")[0]
v: (-1 _ ~(n,101)>101,n) & 1 _ ~(101,n)>n,101
i: (-1+&v),1+&v;  j:i[&v[i]=0];  v[j]:2;
v[& (-1 _ 0,v=2) & v=0]:3; v[& (1 _ (v=2),0) & v=0]:3;
v[-1 + & (v=3) & (-1!2=v) & n<-1!n]:4
v[ 1 + & (v=3) & ( 1!2=v) & n< 1!n]:4; 	v[998 999]:4 5;
i: &v=0;  v[i]:4;  v[i[& n[i-1]>n[i]]-1]:5;
i: &v=0;  j:i[&v[i-1]=3];  v[j]:4;  v[&v=0]:5;
j: & (3=v) & 3=1!v;
i: j[& n[j+1]<n[j]];  v[i]:4;
i: j[& n[j+1]>n[j]];  v[i+1]:4;
v[ 1 + & (v=4) & ( 1!3=v) & n< 1!n]:5
i: j[& n[j+2]>n[j+1]];  v[i+2]:5;
i: j[& n[j-1]>n[j]];  v[i-1]:5;
v[ 1 + & (v=5) & ( 1!4=v) & n<1!n ]:6
i: &(2=v) & 2=1!v;  j:i[&n[i]>n[i+1]];  v[j]:3;  j:i[&n[i]<n[i+1]];  v[j+1]:3;
+/v

```
Problem 5b
```
n: . (1 _ 0: "/home/tom/corona/input4")[0]
v: (-1 _ ~(n,101)>101,n) & 1 _ ~(101,n)>n,101
i: (-1+&v),1+&v;  j:i[&v[i]=0];  v[j]:2;
v[& (-1 _ 0,v=2) & v=0]:3; v[& (1 _ (v=2),0) & v=0]:3;
v[-1 + & (v=3) & (-1!2=v) & n<-1!n]:4
v[ 1 + & (v=3) & ( 1!2=v) & n< 1!n]:4; 	v[998 999]:4 5;
i: &v=0;  v[i]:4;  v[i[& n[i-1]>n[i]]-1]:5;
i: &v=0;  j:i[&v[i-1]=3];  v[j]:4;  v[&v=0]:5;
j: & (3=v) & 3=1!v;
i: j[& n[j+1]<n[j]];  v[i]:4;
i: j[& n[j+1]>n[j]];  v[i+1]:4;
v[ 1 + & (v=4) & ( 1!3=v) & n< 1!n]:5
i: j[& n[j+2]>n[j+1]];  v[i+2]:5;
i: j[& n[j-1]>n[j]];  v[i-1]:5;
v[ 1 + & (v=5) & ( 1!4=v) & n<1!n ]:6
i: &(2=v) & 2=1!v;  j:i[&n[i]>n[i+1]];  v[j]:3;  j:i[&n[i]<n[i+1]];  v[j+1]:3;
(-2 _ "[",/($v),\:", "),"]"

```
Problem 13
```
Where I've gotten to with Problem 13:
This routine will generate the list s which contains the number of entries not divisible by 7 
in the first 1337 rows

s: 1337 # 0;  s[0 1]:1 2;  v:2 2#0 1;
i:2
while[ i<1337
  v:(v,,0 0) + ((,0 0),v)
  j:&v[;1]>1000000008;  v[j;0]:v[j;0]+1;  v[j;1]:v[j;1]!1000000008;
  t: +/0<v[;1]!7
  s[i]:t
  i+:1 ]
  
Note that
  +/s
199920 	       	      /	the sum	is correct
  +/s[!343]
21952  	       	      /	the sum	of the first 343 elements
  +/s[343+!343]
43904  	       	      /	the sum of the 2nd 343 elements, which is 2*21952
  +/s[(2*343)+!343]
65856  	       	      /	the sum of the 3rd 343 elements, which is 3*21952
  1337. % 343
3.897959       	      /	number of partitions of	size 343
  1337!343
308   	       	      / number of elements in last partial partition
  +/ 4 * 308 # s      
68208  	       	      /	the sum of 4 times the first 308 elements
  +/ 21952 43904 65856 68208
199920 	       	      /	we get the correct result     

Let z:1337
Then putting this into a one-liner
  (+/ (+/s[!343]) * 1 + ! z % 343) + +/ (1+ z % 343) * (z ! 343)#s
199920 	       	     / we get the correct ressut

Let z:133701337
We get
  (+/ (+/s[!343]) * 1 + ! z % 343) + +/ (1+ z % 343) * (z ! 343)#s
1667739070939200

But this is the	wrong answer, so, there must be something missing.
```
Problem 14a
```
s: * 0: "/home/tom/corona/input14a"
ss:#s;  c:0;  k:1;
while[ k<ss-1
       i:0;  j:ss-k;  jj:!j;
       while[ i<(ss+2)-((ss+1)-k)
              t:s[i+jj]
              if[ ((*t)=*|t)
                  c:c+1
                  /    \ (,/($c,i,j),'" "),t
                  if[ 2<#t
                      n:2
                      while[ n<#t
                             if[ (&/(n#t)=|n#t) & &/(n#t)=n#|t
                                 c:c+1
                                 /   \ (,/($c,i,j),'" "),t," ",t[!n]
                               ]
                             n:n+1 ] ] ]
              i:i+1 ]
       \ k,c; k:k+1; ]

```
Problem 14b
```
s: * 0: "/home/tom/corona/input14b"
ss:#s; 	c:0;  d:0;  k: 1;
while[ k<ss-1
       if[ c>1000000007
           d:d+1;  c:c!1000000007; ]
       \ k,d,c
       i:0;  j:ss-k;  jj:!j;
       while[ i<(ss+2)-((ss+1)-k)
              t:s[i+jj]
              if[ ((*t)=*|t)                
                  c:c+1
                  if[ 2<#t
                      n:2
                      w: 1 + *& ~t= |t
                      if[ w=1; w:#t ]
                      while[ n<w
                             if[ (&/(n#t)=|n#t) & &/(n#t)=n#|t
                                 c:c+1 ]
                             n:n+1 ] ] ]
              i:i+1 ]
       \ k,d,c;  k:k+1; ]

```