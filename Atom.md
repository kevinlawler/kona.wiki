<code>@x</code>: Is the argument an atom? This returns either 0 or 1.

<pre>
<code>
  @1
1
  @4 5 6
0
  @`s
1
  @`s`t`u
0
  @{x}
1
  @.((`a;1);(`b;2))
1
</code>
</pre>