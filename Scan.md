<h2>Scan Monad</h2>

<code>f:monad</code>

<h3><u>Trace until repeat</u></h3>

<code>f\x</code>

Applies the function <code>f</code> to <code>x</code> collecting the result of each successive application until a result is repeated.

<pre>
  (1!)\1 2 3 4
(1 2 3 4
 2 3 4 1
 3 4 1 2
 4 1 2 3)
  {(x+2%x)%2}\1    / Newton iteration
(1;1.5;1.416667;1.414216;1.414214;1.414214)
</pre>

<h3><u>Trace n times</u></h3>

<code>n f\x n:int</code>

Applies the function <code>f</code> to <code>x</code> <code>n</code> times collecting the result of each application.

<pre>
  10 (2*)\1
1 2 4 8 16 32 64 128 256 512 1024
  5 (|+\)\1 1    / Fibonacci numbers
(1 1
 2 1
 3 2
 5 3
 8 5
 13 8)
</pre>

<h3><u>Trace while true</u></h3>

<code>b f\x</code>

Applies the function <code>f</code> to <code>x</code> while the expression <code>b</code> is true, the result of each application is collected and assembled into the final result.

<pre>
  (100>)(3*)\1
1 3 9 27 81 243
  (1&lt;){:[x!2;1+3*x;_ x%2]}\13    / Collatz sequence
13 40 20 10 5 16 8 4 2 1
</pre>

<h2>Scan Dyad</h2>

<code>f\x f:dyad</code>

Applies the dyadic function <code>f</code> between the elements of each prefix of <code>x</code> giving a result with <code>#x</code> elements.<br />
The prefixes of <code>x</code> are <code>n#x</code>, for <code>n</code> from <code>1</code> to <code>#x</code>: <code>{(1+!#x)#\:x}</code>

<pre>
  +\1 2 3 4 5
1 3 6 10 15
  *\10#2
2 4 8 16 32 64 128 256 512 1024
  ,\1 2 3 4 5
(1
 1 2
 1 2 3
 1 2 3 4
 1 2 3 4 5)
</pre>

<h2>Scan (General)</h2>

<code>f\\[x0;x1;...;xn]</code>