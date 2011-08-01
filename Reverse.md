<code>|x</code>: Reverse the order of a list. Reverse is the identity function on atoms.

<pre>
  |0 1 2
2 1 0
  *|0 1 2    /first-reverse, take the last element of a list
2
  |1
1
  |!0    /empty lists preserve type
!0
  |0#0.0
0#0.0
  |()
()
</pre>