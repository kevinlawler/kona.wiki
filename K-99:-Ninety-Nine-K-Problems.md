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
pack2: {x@=x}    / = is built-in "group" operator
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
rndselect: {x@(-y)?#x}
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