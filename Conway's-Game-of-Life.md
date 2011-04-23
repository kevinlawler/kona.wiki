An implementation of [[Conway's Game of Life|http://en.wikipedia.org/wiki/Conway's_Game_of_Life]].  
This uses the same approach as the [[APL version|http://www.youtube.com/watch?v=a9xAKttWgP4]].

<pre>
/ To run type:  disp brd

amd: {.[x;(_((^x)-^y)%2)+!:'^y;:;y]}    / Amend and center
pnt: {|/y=\:x#!*/x}                     / Generate pentominoes

fpt: pnt[3 3;1 2 3 4 7]                 / F-pentomino
gld: pnt[3 3;1 5 6 7 8]                 / Glider

brd:  amd[5 7#0;fpt]                    / Board with fpt centered
brd2: amd[20 20#0;fpt]                  / Larger board with fpt
brd3: amd[20 20#0;gld]                  / Glider centered

life: {|/(1;x)&3 4=\:+/,/2{-1 0 1!'\:x}/x}

disp: {`0:".#"[a:life x],"\n";a}        / Display with chars
dfix: disp/                             / Display until fixed point is reached
</pre>

Explanation
-----------

To calculate the next generation we must first determine how many living neighbours a cell has. The neighbours of a cell are all cells that are horizontally, vertically and diagonally adjacent. Based on the neighbour count one of the following rules is applied to each cell:

- Any live cell with fewer than two live neighbours dies, as if caused by under-population.
- Any live cell with two or three live neighbours lives on to the next generation.
- Any live cell with more than three live neighbours dies, as if by overcrowding.
- Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.

<h3>Neighbours</h3>

An example 4 by 4 grid is used to demonstrate the calculations. Zero indicates a dead cell and one a living cell:
<pre>grid: |/5 6 10=\:4 4#!16</pre>
<table>
  <tr>
    <td>
<pre>
0 0 0 0
0 1 1 0
0 0 1 0
0 0 0 0</pre>
    </td>
  </tr>
</table>


Shifting (done with [rotating](rotate_mod)) the grid by one place in each vertical direction and summing the resulting arrays gives the vertical neighbour count of each cell:

<pre>vert: 1 -1!\:grid</pre>
<table>
  <tr>
    <th>Up</th>
    <th>Down</th>
  </tr>
  <tr>
    <td>
      <pre>
0 1 1 0
0 0 1 0
0 0 0 0
0 0 0 0</pre>
    </td>
    <td>
      <pre>
0 0 0 0
0 0 0 0
0 1 1 0
0 0 1 0</pre>
    </td>
  </tr>
</table>

<pre>vcount: +/vert</pre>
<table>
  <tr>
    <td>
<pre>
0 1 1 0
0 0 1 0
0 1 1 0
0 0 1 0</pre>
    </td>
  </tr>
</table>

The grid is then rotated by one in each horizontal direction:

<pre>horiz: 1 -1!'\:grid</pre>
<table>
  <tr>
    <th>Left</th>
    <th>Right</th>
  </tr>
  <tr>
    <td>
      <pre>
0 0 0 0
1 1 0 0
0 1 0 0
0 0 0 0</pre>
    </td>
    <td>
      <pre>
0 0 0 0
0 0 1 1
0 0 1 0
0 0 0 0</pre>
    </td>
  </tr>
</table>

The result of summing the horizontally rotated grids is the horizontal neighbour count of each cell:

<pre>hcount: +/horiz</pre>
<table>
  <tr>
    <td>
<pre>
0 0 0 0
1 1 1 1
0 1 0 1
0 0 0 0</pre>
    </td>
  </tr>
</table>

A cell on a diagonal from another cell must also be counted as a neighbour. A diagonally rotated grid is produced  by rotating the already rotated grids in a direction perpendicular to their original rotation direction i.e. If a grid was rotated vertically it is rotated horizontally.

<pre>diag: 1 -1!'\:horiz</pre>
<table>
  <tr>
    <th></th>
    <th>Left</th>
    <th>Right</th>
  </tr>
  <tr>
   <td><b>Up</b></td>
    <td>
      <pre>
1 1 0 0
0 1 0 0
0 0 0 0
0 0 0 0</pre>
    </td>
    <td>
      <pre>
0 0 1 1
0 0 0 1
0 0 0 0
0 0 0 0</pre>
    </td>
  </tr>
  <tr>
    <td><b>Down</b></td>
    <td>
      <pre>
0 0 0 0
0 0 0 0
1 0 0 0
1 1 0 0</pre>
    </td>
    <td>
      <pre>
0 0 0 0
0 0 0 0
0 0 0 1
0 0 1 1</pre>
    </td>
  </tr>
</table>

Summing the resulting grids gives us the diagonal neighbour count of each cell:

<pre>dcount: +/,/diag
</pre>

<table>
  <tr>
    <td>
<pre>
1 1 1 1
0 1 0 1
1 1 1 1
0 1 0 1</pre>
    </td>
  </tr>
</table>

Finally, adding up the individual neighbour counts gives us the total neighbour count for each cell. The original grid is also added to give living cells a neighbour count one greater than their true neighbour count, this will be useful later in calculating the next generation:

<pre>neigh: hcount+vcount+dcount+grid</pre>

<table>
  <tr>
    <th>grid</th>
    <th>True Count</th>
    <th>Count + grid</th>
  </tr>
  <tr>
    <td>
<pre>
0 0 0 0
0 1 1 0
0 0 1 0
0 0 0 0</pre>
    </td>
    <td>
<pre>
1 2 2 1
1 2 2 2
1 3 2 2
0 1 1 1</pre>
    </td>
    <td>
<pre>
1 2 2 1
1 3 3 2
1 3 3 2
0 1 1 1</pre>
    </td>
  </tr>
</table>

<h3>Next Generation</h3>

After calculating the neighbour count for each cell the next generation of life may be produced using the four rules. A living cell with two or three neighbours lives on and a dead cell with three neighbours is brought to life, any other cell remains dead or dies.

The calculated neighbour count for living cells is one greater than their true count, this means that to determine which cells will live on or become alive it is enough to select cells that have a neighbour count of 3 and cells that have a neighbour count of 4 and exist on the original grid.

<pre>check: 3 4=\:neigh</pre>

<table>
  <tr>
    <th>3</th>
    <th>4</th>
  </tr>
  <tr>
    <td>
<pre>
0 0 0 0
0 1 1 0
0 1 1 0
0 0 0 0</pre>
    </td>
    <td>
<pre>
0 0 0 0
0 0 0 0
0 0 0 0
0 0 0 0</pre>
    </td>
  </tr>
</table>

Checking if the cells with neighbour count 4 exist on the original grid:

<pre>four: grid&check[1]</pre>

<table>
  <tr>
    <td>
<pre>
0 0 0 0
0 0 0 0
0 0 0 0
0 0 0 0</pre>
    </td>
  </tr>
</table>

Combining the results of the two checks above to form the next generation:

<pre>gen: check[0]|four</pre>
<table>
  <tr>
    <td>
<pre>
0 0 0 0
0 1 1 0
0 1 1 0
0 0 0 0</pre>
    </td>
  </tr>
</table>