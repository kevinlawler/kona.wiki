<h2>Typedefs</h2>

<table>
  <tr>
    <th>Type</th>
    <th>Definition</th>
  </tr>
  <tr>
    <td><code>void *</code></td>
    <td><code>V</code></td>
  </tr>
  <tr>
    <td><code>long</code></td>
    <td><code>I</code></td>
  </tr>
  <tr>
    <td><code>double</code></td>
    <td><code>F</code></td>
  </tr>
  <tr>
    <td><code>char</code></td>
    <td><code>C</code></td>
  </tr>
  <tr>
    <td><code>char *</code></td>
    <td><code>S</code></td>
  </tr>
  <tr>
    <td><code>const char *</code></td>
    <td><code>cS</code></td>
  </tr>
  <tr>
    <td><code>unsigned char</code></td>
    <td><code>UC</code></td>
  </tr>
  <tr>
    <td><code>unsigned long</code></td>
    <td><code>UI</code></td>
  </tr>
</table>

<h2>Macros</h2>

<h3>Definitions</h3>

<table>
  <tr>
    <th>Macro</th>
    <th>Definition</th>
  </tr>

  <tr>
    <td><code>Z</code></td>
    <td><code>static</code></td>
  </tr>
  <tr>
    <td><code>O</code></td>
    <td><code>printf</code></td>
  </tr>
  <tr>
    <td><code>R</code></td>
    <td><code>return</code></td>
  </tr>
  <tr>
    <td><code>SW</code></td>
    <td><code>switch</code></td>
  </tr>
  <tr>
    <td><code>CS(n,x)</code></td>
    <td><code>case n:x;break;</code></td>
  </tr>
  <tr>
    <td><code>CSR(n,x)</code></td>
    <td><code>case n:x;</code></td>
  </tr>
  <tr>
    <td><code>CD</code></td>
    <td><code>default</code></td>
  </tr>
    <tr>
    <td><code>II</code></td>
    <td><code>LONG_MAX</code></td>
  </tr>
  <tr>
    <td><code>IN</code></td>
    <td><code>LONG_MIN</code></td>
  </tr>
  <tr>
    <td><code>FI</code></td>
    <td><code>1/0.0</code></td>
  </tr>
  <tr>
    <td><code>FN</code></td>
    <td><code>0/0.0</code></td>
  </tr>
</table>

<h3>Utility</h3>

<table>
  <tr>
    <th>Macro</th>
    <th>Definition</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td><code>xt</code></td>
    <td><code>x->t</code></td>
    <td>Type of array <code>x</code></td>
  </tr>
  <tr>
    <td><code>xn</code></td>
    <td><code>x->n</code></td>
    <td>Number of elements in array <code>x</code></td>
  </tr>
  <tr>
    <td><code>P(x,y)</code></td>
    <td><code>{if(x)R(y);}</code></td>
    <td>If <code>x</code> is true return <code>y</code></td>
  </tr>
  <tr>
    <td><code>U(x)</code></td>
    <td><code>P(!(x),0)</code></td>
    <td>If <code>x</code> is false return <code>0</code><br/>Example usage:<br />
<code>K z=newK(0,3); U(z)</code><br/>
means create new list with 3 elements, but <br/>if could not, return 0
</td>
  </tr>
  <tr>
    <td><code>GC</code></td>
    <td><code>goto cleanup</code></td>
    <td>Jump to the cleanup section within a function</td>
  </tr>
  <tr>
    <td><code>AE(x)</code></td>
    <td><code>(sizeof(x)/sizeof(x[0]))</code></td>
    <td>Number of elements in array <code>x</code></td>
  </tr>
  <tr>
    <td><code>diff(x,y)</code></td>
    <td><code>(((V*)(x)) - (V*)(y))</code></td>
    <td>Difference between pointers <code>x</code> and <code>y</code></td>
  </tr>
  <tr>
    <td><code>in(x,y)</code></td>
    <td><code>(diff(x,y) &lt; AE(y) && diff(x,y)>=0)</code></td>
    <td>Check if pointer <code>x</code> is inside the range of <code>y</code></td>
  </tr>

</table>

<h3>Iteration</h3>

Loop from <code>0</code> to <code>n-1</code> executing statement <code>x</code> on each iteration. <code>i</code> is initially <code>0</code> and is incremented on each iteration, <code>_i</code> is set to the value of <code>n</code>.<br/>

For the macros DO2 and DO3 the variable <code>i</code> is replaced by <code>j</code> and <code>k</code>, <code>_i</code> by <code>_j</code> and <code>_k</code> respectively.

<table>
  <tr>
  </tr>
  <tr>
    <td><code>DO(n,x)</code></td>
    <td><code>{I i=0,_i=(n);for(;i&lt;_i;++i){x;}}</code></td>
  </tr>
    <tr>
    <td><code>DO2(n,x)</code></td>
    <td><code>{I j=0,_j=(n);for(;j&lt;_j;++j){x;}}</code></td>
  </tr>
  <tr>
    <td><code>DO3(n,x)</code></td>
    <td><code>{I k=0,_k=(n);for(;k&lt;_k;++k){x;}}</code></td>
  </tr>
</table>

<h3>Errors</h3>

<table>
  <tr>
    <th>Macro</th>
    <th>Error</th>
  </tr>
  <tr>
    <td><code>ME</code></td>
    <td>Memory(wsfull)</td>
  </tr>
  <tr>
    <td><code>TE</code></td>
    <td>Type</td>
  </tr>
  <tr>
    <td><code>VE</code></td>
    <td>Valence</td>
  </tr>
  <tr>
    <td><code>PE</code></td>
    <td>Parse</td>
  </tr>
  <tr>
    <td><code>IE</code></td>
    <td>Int</td>
  </tr>
  <tr>
    <td><code>XE</code></td>
    <td>Index</td>
  </tr>
  <tr>
    <td><code>LE</code></td>
    <td>Length</td>
  </tr>
  <tr>
    <td><code>RE</code></td>
    <td>Rank</td>
  </tr>
    <tr>
    <td><code>NE</code></td>
    <td>Nonce</td>
  </tr>
      <tr>
    <td><code>DOE</code></td>
    <td>Domain</td>
  </tr>
  <tr>
    <td><code>NYI</code></td>
    <td>Not yet implemented</td>
  </tr>
</table>

<h2>K Object</h2>

<h3>Definition</h3>

<code>typedef struct k0{I c,t,n;struct k0 *k[1];} *K;</code>

<table>
  <tr>
    <th>Field</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td><code>I c</code></td>
    <td>Reference Count</td>
  </tr>
  <tr>
    <td><code>I t</code></td>
    <td>Type</td>
  </tr>
  <tr>
    <td><code>I n</code></td>
    <td>Number of elements</td>
  </tr>
  <tr>
    <td><code>struct k0 *k[1]</code></td>
    <td>Pointer to object's data. It is array to allow<br/>"bracket" indexing, like here:<br/>

<code>K z=newK(0,3); U(z)
kK(z)[0]=Ki(10);
kK(z)[1]=Kf(1.1);
kK(z)[2]=_n();</code>

</td>
  </tr>
</table>

An object's type <code>t</code> is an integer in the interval <code>[-4,7]</code>. A negative integer indicates that the object is an array of the corresponding type, the object will have more than one element of the type.

<table>
  <tr>
    <th>Type</th>
    <th>Scalar</th>
    <th>Array</th>
  </tr>
  <tr>
    <td>List</td>
    <td>0</td>
  <tr>
  <tr>
    <td>Integer</td>
    <td>1</td>
    <td>-1</td>
  <tr>
  <tr>
    <td>Float</td>
    <td>2</td>
    <td>-2</td>
  <tr>
  <tr>
    <td>Char</td>
    <td>3</td>
    <td>-3</td>
  <tr>
  <tr>
    <td>Symbol</td>
    <td>4</td>
    <td>-4</td>
  <tr>
  <tr>
    <td>Dictionary</td>
    <td>5</td>
  <tr>
  <tr>
    <td>Null</td>
    <td>6</td>
  <tr>
  <tr>
    <td>Function(type 7)</td>
    <td>7</td>
  <tr>
</table>

Refer to [[Data and Execution|Data-and-Execution]] for a more detailed explanation of K objects.

<h3>Accessors</h3>

<table>
  <tr>
    <th>Name</th>
    <th>Definition</th>
    <th>Result</th>
  </tr>
  <tr>
    <td><code>ke(x)</code></td>
    <td><code>(((K)x)->k)</code></td>
    <td>K pointer to object's data</td>
  </tr>
  <tr>
    <td><code>kK(x)</code></td>
    <td><code>ke(x)</code></td>
    <td>K pointer to object's data</td>
  </tr>
  <tr>
    <td><code>kI(x)</code></td>
    <td><code>((I*)ke(x))</code></td>
    <td>I pointer to I data</td>
  </tr>
  <tr>
    <td><code>kF(x)</code></td>
    <td><code>((F*)ke(x))</code></td>
    <td>F pointer to F data</td>
  </tr>
  <tr>
    <td><code>kC(x)</code></td>
    <td><code>((C*)ke(x))</code></td>
    <td>C pointer to C data</td>
  </tr>
    <tr>
    <td><code>kS(x)</code></td>
    <td><code>((S*)ke(x))</code></td>
    <td>S pointer to S data</td>
  </tr>
  </tr>
    <tr>
    <td><code>kV(x)</code></td>
    <td><code>((V*)ke(x))</code></td>
    <td>Void pointer to object's data</td>
  </tr>
  </tr>
    <tr>
    <td><code>kVC(x)</code></td>
    <td><code>((K)kV(x)[CODE])</code></td>
    <td>K pointer to CODE void pointer in a type 7 object</td>
  </tr>
  </tr>
    <tr>
    <td><code>kW(x)</code></td>
    <td><code>((V*)kS(kVC(x)))</code></td>
    <td>Void pointer to string in CODE of a type 7 object</td>
  </tr>
</table>

<h3>Creation</h3>

<table>
  <tr>
    <td><code>K newK(I t,I n)</code></td>
    <td>Creates a K object with type <code>t</code> and number of elements <code>n</code></td>
  </tr>
</table>

<table>
  <tr>
    <th>Function</th>
    <th>Result</th>
  </tr>
  <tr>
    <td><code>K Ki(I x)</code></td>
    <td>K object of type <code>I</code> with an element <code>x</code></td>
  </tr>
  <tr>
    <td><code>K Kf(F x)</code></td>
    <td>K object of type <code>F</code> with an element <code>x</code></td>
  </tr>
  <tr>
    <td><code>K Kc(C x)</code></td>
    <td>K object of type <code>C</code> with an element <code>x</code></td>
  </tr>
  <tr>
    <td><code>K Ks(S x)</code></td>
    <td>K object of type <code>S</code> with an element <code>x</code></td>
  </tr>
  <tr>
    <td><code>K Kd()</code></td>
    <td>Empty dictionary object</td>
  </tr>
  <tr>
    <td><code>K Kn()</code></td>
    <td>Null object</td>
  </tr>
  <tr>
    <td><code>K Kv()</code></td>
    <td>Function(type 7) object</td>
  </tr>
</table>

<h2>Sample Code</h2>

Defining a simple function to calculate the average of an integer array.

<pre>
K average(K x)
{
  I sum=0; K z;
  P(1!=ABS(xt),DOE);        // Check if object is of type integer, return a domain error if it isn't
  DO(xn, sum+=kI(x)[i]);    // Sum the elements of the array
  U(z=Kf(sum/(F)xn));       // Generate a float object with a single element equal to the average
  R z;                      // Return the average
}
</pre>