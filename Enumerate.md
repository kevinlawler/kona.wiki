<code>!x x:int</code> is the enumeration of an int atom, i.e., the ints n where 0 &lt;= n &lt; x.

<pre>
  !0
!0
  !10
0 1 2 3 4 5 6 7 8 9
  !15
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
</pre>

<code>!x x:int_vector</code> is odometer.

<pre>
  !2 3
(0 0
 0 1
 0 2
 1 0
 1 1
 1 2)
</pre>

<code>!x x:char</code> enumerates the _files_ in the directory x: the output from "ls (x)".

<pre>
  !"/"
("altroot"
 "bak"
 "bin"
 "boot"
 "bsd"
 "bsd.rd"
 "bsd.sp"
 "dev"
 "etc"
 "home"
 "mnt"
 "proc"
 "root"
 "sbin"
 "share"
 "sys"
 "tmp"
 "usr"
 "var"
 "vc")
</pre>

<code>!x x:dict</code> enumerates the _key_ in a [[dictionary|dictionaries]].

<pre>
  d:.()
.()
  d.foo:23
23
  d.bar:!10
0 1 2 3 4 5 6 7 8 9
  d
.((`foo;23;)
  (`bar
   0 1 2 3 4 5 6 7 8 9
   ))
  !d
`foo `bar
</pre>