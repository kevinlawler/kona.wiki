<code>x=y</code>: Are the elements equal? It is type-insensitive and uses tolerant floating-point comparisons. Equals returns an atom or a conforming list. Compare "[[Match]]" 

<pre>
<code>
  1 = 0 1 2
0 1 0
  1 2 3 = 1 2 4
1 1 0
  1=1.0
1
  0 1 2 = (0 0 0;1 1 1;3 3 3)
(1 1 1
 1 1 1
 0 0 0)
</code>
</pre>