<code>&gt;x</code> (grade-down) is the same as [[grade-up]] (<code>&lt;x</code>), except it orders the permutation highest-to-lowest.

<pre>
  x:0 5 1 3 4 9 7
0 5 1 3 4 9 7
  x[&lt;x]       / x[grade-up x] - sort ascending
0 1 3 4 5 7 9
  x[&gt;x]       / x[grade-down x] - sort descending
9 7 5 4 3 1 0
</pre>