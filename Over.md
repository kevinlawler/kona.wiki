<h2>Over Monad</h2>

<code>f:monad</code>

<h3><u>Apply until fixed</u></h3>

<code>f/x</code>

Applies the function <code>f</code> to <code>x</code> until a fixed point is reached: <code>(f f x) ~ f x</code>.

<pre>
  %[;2]/50
0.0
  {1+%x}/1                      / golden ratio
1.618034
  _cos/1
0.7390851
  ,//(1;(2 3;(4 5;6);7 8);9)    / flatten
1 2 3 4 5 6 7 8 9
</pre>

<h3><u>Apply n times</u></h3>

<code>n f/x n:int</code>

Applies the function <code>f</code> to <code>x</code> <code>n</code> times.

<pre>
  4 (2+)/0
8
  (2+)(2+)(2+)(2+)0
8
  6 (10*)/1
1000000
  {x{x,+/-2#x}/!2} 5    / Fibonacci numbers
0 1 1 2 3 5 8
</pre>

<h3><u>Apply while true</u></h3>

<code>b f/x</code>

Applies the <code>f</code> to <code>x</code> while the expression <code>b</code> is true.

<pre>
  (1e6>)(2*)/1
1048576
  {|/x!'4 5 6 13}(1+)/1
780
</pre>

<h2>Over Dyad</h2>

<code>f/x f:dyad</code>

Applies the dyadic function <code>f</code> between the elements of <code>x</code>.

<pre>
  +/1 2 3 4 5
15
  1+2+3+4+5
15
  -/1 2 3 4 5
-13
  1-2-3-4-5
-13
  {y-x}/1 2 3 4 5
3
  5-4-3-2-1
3
</pre>

Applying a function using over on an empty list returns the identity element of the function:

<pre>
  +/!0
0
  */!0
1
</pre>

In the case of <code>x f/ y</code> the <code>x</code> is the initial value, i.e.:

<pre>
  2+/!6
17
</pre>

<h2>Over (General)</h2>
f/[x0;x1;x1;...;xn] or {x+y+z}/[a;b;c] or {[a;b;c;d] ...}/[e;f;g;h]