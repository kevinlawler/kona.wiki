K translation of [[Ninety-Nine Prolog Problems|https://sites.google.com/site/prologsite/prolog-problems]]

<h2>Problem 1</h2>
Find the last element of a list.

<h3>Example</h3>
<pre>
  last "abcdef"
"f"
</pre>

<h3>Solution</h3>
<pre>
last : *|:           / reverse, take first
last2: {x@-1+#x}     / index at length-1
last3: {:[1=#x;x;_f 1_ x]}
last4: {-1#x}        / take 1 from end
</pre>

<h2>Problem 2</h2>
Find the last but one element of a list.

<h3>Example</h3>
<pre>
  butlast "abcdef"
"e"
</pre>

<h3>Solution</h3>
<pre>
butlast : {(|x)@1}
butlast2: {x@-2+#x}
butlast3: {:[2=#x;*x;_f 1_ x]}
butlast4: *-2!
</pre>

<h2>Problem 3</h2>
Find the K'th element of a list.

<h3>Example</h3>
<pre>
  elementat["abcdef";3]
"c"
</pre>

<h3>Solution</h3>
<pre>
elementat : {x@y-1}
elementat2: {*(y-1)(1_)/x}
elementat2: {:[y=1;*x;_f[1_ x;y-1]]}
</pre>

<h2>Problem 4</h2>
Find the number of elements of a list.

<h3>Example</h3>
<pre>
  length 1 2 3 4
4
</pre>

<h3>Solution</h3>
<pre>
length : #:
length2: {+/*:'1,'x}
</pre>

<h2>Problem 5</h2>
Reverse a list.

<h3>Example</h3>
<pre>
  reverse "abcdef"
"fedcba"
</pre>

<h3>Solution</h3>
<pre>
reverse : |:
reverse2: {x@(-1+l)-!l:#x}
reverse3: {:[1=#x;x;_f[1_ x],*x]}
</pre>

<h2>Problem 6</h2>
Find out whether a list is a palindrome.

<h3>Example</h3>
<pre>
  ispalindrome "aacbcaa"
1
</pre>

<h3>Solution</h3>
<pre>
ispalindrome: {x~|x}
</pre>

<h2>Problem 7</h2>
Flatten a nested list structure.

<h3>Example</h3>
<pre>
  flatten ((1;2 3);(4;(5;(6;7)));8)
1 2 3 4 5 6 7 8
</pre>

<h3>Solution</h3>
<pre>
flatten: ,//
</pre>

<h2>Problem 8</h2>
Eliminate consecutive duplicates of list elements.

<h3>Example</h3>
<pre>
  compress "aaaabccaadeeee"
"abcade"
</pre>

<h3>Solution</h3>
<pre>
compress : {x@&1,~=':x}
range : ?    / built in operator
</pre>

<h2>Problem 9</h2>
Pack consecutive duplicates of list elements into sublists.

<h3>Example</h3>
<pre>
  pack "aaaabccaadeeee"
("aaaa"
 ,"b"
 "cc"
 "aa"
 ,"d"
 "eeee")
</pre>

<h3>Solution</h3>
<pre>
pack: {(&1,~=':x)_ x}
</pre>

<h2>Problem 10</h2>
Run-length encoding of a list.

<h3>Example</h3>
<pre>
  encode "aaaabccaadeeee"
((4;"a")
 (1;"b")
 (2;"c")
 (2;"a")
 (1;"d")
 (4;"e"))
</pre>

<h3>Solution</h3>
<pre>
encode: {(#:'a),'*:'a:pack x}
</pre>

<h2>Problem 11</h2>
Modified run-length encoding.

<h3>Example</h3>
<pre>
  encodemod "aaaabccaadeeee"
((4;"a")
 ,"b"
 (2;"c")
 (2;"a")
 ,"d"
 (4;"e"))
</pre>

<h3>Solution</h3>
<pre>
encodemod: {{:[1=l:#x;x;l,?x]}'pack x}
</pre>

<h2>Problem 12</h2>
Decode a run-length encoded list.

<h3>Example</h3>
<pre>
  decodemod ((4;"a");"b";(2;"c");(2;"a");"d";(4;"e"))
"aaaabccaadeeee"
</pre>

<h3>Solution</h3>
<pre>
decodemod: ,/{:[2=#x;(*x)#x@1;x]}'
decodemod2: ,/#/'
</pre>

<h2>Problem 13</h2>
Run-length encoding of a list (direct solution).<br />
Don't explicitly create the sublists containing the duplicates, only count them.

<h3>Example</h3>
<pre>
  encodedir "aaaabccaadeeee"
((4;"a")
 ,"b"
 (2;"c")
 (2;"a")
 ,"d"
 (4;"e"))
</pre>

<h3>Solution</h3>
<pre>
encodedir: {(-':a,#x),'x@a:&1,~=':x}
</pre>

<h2>Problem 14</h2>
Duplicate the elements of a list.

<h3>Example</h3>
<pre>
  dupl "abccd"
"aabbccccdd"
</pre>

<h3>Solution</h3>
<pre>
dupl : ,/2#'
dupl2: ,/{x,x}'
</pre>

<h2>Problem 15</h2>
Duplicate the elements of a list a given number of times.

<h3>Example</h3>
<pre>
  repl["abccd";3]
"aaabbbccccccddd"
</pre>

<h3>Solution</h3>
<pre>
repl: {,/y#'x}
</pre>

<h2>Problem 16</h2>
Drop every N'th element from a list.

<h3>Example</h3>
<pre>
  dropevery["abcdefghij";3]
"abdeghj"
</pre>

<h3>Solution</h3>
<pre>
dropevery : {x@&~(#x)#((y-1)#0),1}
dropevery2: {x _di-1+y*1+!(#x)%y}
</pre>

<h2>Problem 17</h2>
Split a list into two parts; the length of the first part is given.<br />
Do not use any predefined predicates.

<h3>Example</h3>
<pre>
  split["abcdefghij";3]
("abc"
 "defghij")
</pre>

<h3>Solution</h3>
<pre>
split : {(y#x;y _ x)}
split2: {(0,y)_ x}
split3: {(x@!y;x@y+!(#x)-y)}
</pre>

<h2>Problem 18</h2>
Extract a slice from a list.

<h3>Example</h3>
<pre>
  slice["abcdefghij";3;7]
"cdef"
</pre>

<h3>Solution</h3>
<pre>
slice : {(y-1)_(z-1)#x}
slice2: {x@(y-1)+!z-y}
</pre>

<h2>Problem 19</h2>
Rotate a list N places to the left.

<h3>Example</h3>
<pre>
  rotate["abcdefghij";3]
"defghijabc"
</pre>

<h3>Solution</h3>
<pre>
rotate : {y!x}
rotate2: {,/(y>0)|:/split[x;y]}
</pre>

<h2>Problem 20</h2>
Remove the K'th element from a list.

<h3>Example</h3>
<pre>
  removeat["abcdef";3]
("c"
 "abdef")
</pre>

<h3>Solution</h3>
<pre>
removeat : {(x@y;x _di y:y-1)}
removeat2: {(x@i;x@&~x=x@i:y-1)}
</pre>

<h2>Problem 21</h2>
Insert an element at a given position into a list.

<h3>Example</h3>
<pre>
  insert["abcd";2;"alfa"]
("a"
 "alfa"
 "b"
 "c"
 "d")
</pre>

<h3>Solution</h3>
<pre>
insert : {(l#x),(,z),(l:y-1)_ x}
insert2: {(*s),(,z),,/1_ s:split[x;y]}
insert3: {{x,(,z),y}/split[x;y]}
insert4: {:[y=1;(,z),x;(*x),_f[1_ x;y-1;z]]}
</pre>

<h2>Problem 22</h2>
Create a list containing all integers within a given range.

<h3>Example</h3>
<pre>
  range[3;7]
3 4 5 6 7
  range[9;3]
9 8 7 6 5 4 3
</pre>

<h3>Solution</h3>
<pre>
range: {x+:[0>y-x;-1;1]*!1+_abs y-x}
range: {:[x>y;|y+!x-y-1;x+!y-x-1]}
</pre>

<h2>Problem 23</h2>
Extract a given number of randomly selected elements from a list.

<h3>Example</h3>
<pre>
  rndselect["abcdefgh";3]
"bfe"
</pre>

<h3>Solution</h3>
<pre>
rndselect: {(y{p:1 _draw c:(#:x[0]);i:c#1;i[p]:0;(x[0][&i];x[1],*x[0]@p)}/(x;""))[1]}
</pre>

<h2>Problem 24</h2>
Lotto: Draw N different random numbers from the set 1..M.

<h3>Example</h3>
<pre>
  lotto[6;49]
12 34 15 31 29 22
</pre>

<h3>Solution</h3>
<pre>
lotto : {(-x)?y}
lotto2: {x _draw -y}
</pre>

<h2>Problem 25</h2>
Generate a random permutation of the elements of a list.

<h3>Example</h3>
<pre>
  rndperm["abcdef"]
"efbadc"
</pre>

<h3>Solution</h3>
<pre>
rndperm: {x@(-l)?l:#x}
</pre>

<h2>Problem 26</h2>
Generate the combinations of K distinct objects chosen from the N elements of a list.

<h3>Example</h3>
<pre>
  combin["abcdef";3]
("abc"
 "abd"
 "abe"
 "abf"
 ...
 "def")
</pre>

<h3>Solution</h3>
<pre>
combin: {x@&lt;x:x@{&:'y(?,/(1!)\'1,')/,&x-y}[#x;y]}
</pre>

<h2>Problem 27 (Incomplete)</h2>
Group the elements of a set into disjoint subsets.

<h3>Example</h3>
<pre>
  list:("aldo";"beat";"carla";"david";"evi";"flip";"gary";"hugo";"ida")
  group[list;3]
(("evi"
  "flip"
  "ida")
 ("evi"
  "flip"
  "gary")
 ...)
</pre>

<h3>Solution</h3>
<pre>
group: {combin[x;]'y}
</pre>

<h2>Problem 28</h2>
<h3>a)</h3>
Sorting a list of lists according to length of sublists.

<h3>Example</h3>
<pre>
  lsort[("abc";"de";"fgh";"de";"ijkl";"mn";"o")]
("o"
 "de"
 "de"
 "mn"
 "abc"
 "fgh"
 "ijkl")
</pre>

<h3>Solution</h3>
<pre>
lsort: {x@&lt;#:'x}
</pre>

<h3>b)</h3>
Sorting a list of lists according to length frequency of sublists.

<h3>Example</h3>
<pre>
  lfsort[("abc";"de";"fgh";"de";"ijkl";"mn";"o")]
("ijkl"
 "o"
 "abc"
 "fgh"
 "de"
 "de"
 "mn")
</pre>

<h3>Solution</h3>
<pre>
lfsort: {x@,/f@&lt;f:=#:'x}
</pre>




<h2>Problem 29 (2.01)</h2>
Determine whether a given integer number is prime.

<h3>Example</h3>
<pre>
  isprime ' 0 1 2 4 5
0 0 1 0 1
</pre>

<h3>Solution</h3>
<pre>
isprime: {2~#&~x!'!1+x}
</pre>

<h2>Problem 30 (2.02)</h2>
Determine the prime factors of a given positive integer.

<h3>Example</h3>
<pre>
  primefactors 315
3 3 5 7
</pre>

<h3>Solution</h3>
<pre>
primefactors: {{y%x}':({x>1}{x%*{1_ &~(x!)'!1+x}x}\x)}
</pre>

<h2>Problem 31 (2.03)</h2>
Construct a list containing the prime factors and their multiplicity.

<h3>Example</h3>
<pre>
  multiplicity 315
(2 3
 1 5
 1 7)
</pre>

<h3>Solution</h3>
<pre>
multiplicity: {encode primefactors x}
</pre>

<h2>Problem 32 (2.04)</h2>
Given a range of integers by its lower and upper limit, construct a list of all prime numbers in that range.

<h3>Example</h3>
<pre>
  primes[2;25]
2 3 5 7 11 13 17 19 23
</pre>

<h3>Solution</h3>
<pre>
primes: {x+&isprime'x+!1+y-x}
</pre>

<h2>Problem 33 (2.05)</h2>
Goldbach's conjecture says that every positive even number greater than 2 is the sum of two prime numbers. Example: 28 = 5 + 23. It is one of the most famous facts in number theory that has not been proved to be correct in the general case. Find the two prime numbers that sum up to a given even integer.

<h3>Example</h3>
<pre>
  goldbach 28
5 23
</pre>

<h3>Solution</h3>
<pre>
ppairs:   {,/t,/:\:t:primes[2;x]}
goldbach: {*t@&{x=+/y}[x]'t:ppairs[x]}
</pre>

<h2>Problem 34 (2.06)</h2>
Given a range of integers by its lower and upper limit, print a list of all even numbers and their Goldbach composition.

<h3>Example</h3>
<pre>
  goldbachc[9;20]
(10 3 7
 12 5 7
 14 3 11
 16 3 13
 18 5 13
 20 3 17)
</pre>

<h3>Solution</h3>
<pre>
evens:     {2*((x+1)%2)+!(1+y-x)%2}
goldbachc: {{x,goldbach x}'evens[x;y]}
</pre>

<h2>Problem 35 (2.07)</h2>
Determine the greatest common divisor of two positive integer numbers.

<h3>Example</h3>
<pre>
  gcd[36;63]
9
</pre>

<h3>Solution</h3>
<pre>
gcd: {:[y;_f[y;x!y];x]}
</pre>

<h2>Problem 36 (2.08)</h2>
Determine whether two positive integer numbers are coprime.
Two numbers are coprime if their greatest common divisor equals 1.

<h3>Example</h3>
<pre>
  coprime[35;64]
1
  coprime[35;63]
0
</pre>

<h3>Solution</h3>
<pre>
coprime: {1=gcd[x;y]}
</pre>

<h2>Problem 37 (2.09)</h2>
Calculate Euler's totient function phi(m).
Euler's so-called totient function phi(m) is defined as the number of positive integers r (1 <= r < m) that are coprime to m.

<h3>Example</h3>
<pre>
  phi 10
4
</pre>

<h3>Solution</h3>
<pre>
phi: {+/coprime[x]'!x}
</pre>

<h2>Problem 38 (2.10)</h2>
Calculate Euler's totient function phi(m)(2).
If the list of the prime factors of a number m is known in the form of problem 2.03 then the function phi(m) can be efficiently calculated as follows: Let [[m1,p1],[m2,p2],[m3,p3],...] be the list of prime factors (and their multiplicities) of a given number m. Then phi(m) can be calculated with the following formula:

<pre>
phi(m) = (p1 - 1) * p1^(m1 - 1) * (p2 - 1) * p2^(m2 - 1) * (p3 - 1) * p3^(m3 - 1) * ...
</pre>

<h3>Example</h3>
<pre>
  phi2 10
4
</pre>

<h3>Solution</h3>
<pre>
phi2: {*/{(y-1)*y^x-1}.'multiplicity x};
</pre>

<h2>Problem 39 (2.11)</h2>
Compare the two methods of calculating Euler's totient function.

<h3>Example</h3>
<pre>
  \t phi 10090
806
  \t phi2 10090
7
</pre>