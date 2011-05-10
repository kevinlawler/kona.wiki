<code>n#x</code>: Take first/last n elements from the list (or repeat atom)
<pre>
  3#1 2 3 4 5
1 2 3
  -3#1 2 3 4 5
3 4 5
  3 # 1
1 1 1
</pre>
<code>n m#x</code>: Reshape vector to matrix
<pre>
  2 2 # 1 2 3 4
(1 2
 3 4)
  2 2 # 1
(1 1
 1 1)
</pre>

<code>d1 d2 d3 ... dn#x</code>: Reshape vector to n dimensions, i elements at di
<pre>
      2 2 2 2#1
    (((1 1
       1 1)
      (1 1
       1 1))
     ((1 1
       1 1)
      (1 1
       1 1)))
</pre>