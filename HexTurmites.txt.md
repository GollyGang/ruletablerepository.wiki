<h1>Hex Turmites

Some results regarding turmites which move on a grid of hexagons.<br>
<br>
There are 6 ways to turn, compared to 4 for a square-grid turmite. Therefore, for given numbers of states and colours, there are more hex turmites than square ones. Some of those hex turmites surpass records set by the square turmites.<br>
<br>
Ed Pegg's notation for a turmite's rule-set is suitable only if the number representing a turn is a single digit. This is not true for two of the turns for hex turmites, so I invented my own notation. This begins with s for "square" or (as here) h for "hex". I list the elements of a rule-set in the same order as in Golly's format. I write ';' wherever Golly's notation has "}},{{"; thus, if there are s states and c colours, then there are s-1 semicolons separating s substrings of 6c characters each. I label the colours of cells A, B etc. (the better to distinguish them from the values of the turmite's state). I symbolise turns as follows:<br>

<table>
<tr><th>My letter</th><th>Golly's number</th><th>Turn</th></tr>
<tr><td>f</td><td>1</td><td>forwards</td></tr>
<tr><td>l</td><td>2</td><td>60° left</td></tr>
<tr><td>r</td><td>4</td><td>60° right</td></tr>
<tr><td>p</td><td>8</td><td>120° left</td></tr>
<tr><td>s</td><td>16</td><td>120° right</td></tr>
<tr><td>u</td><td>32</td><td>U-turn</td></tr>
</table>
<br>
For p and s I followed the notation of J Corbin in [hexant](https://github.com/jcorbin/hexant). Admittedly J Corbin uses B for backwards for a U-turn, but I had already chosen u when notating square-grid turmites' rule-sets.<br>
<br>
When giving coordinates, I define the positive y-axis as extending in a direction 120 degrees anticlockwise from the positive x-axis. If you define the positive y-axis as extending in a direction 60 degrees anticlockwise from the positive x-axis, then my (x, y) is your (x-y, y).<br>
<br>
I start each turmite pointing in the positive x-direction (1, 0), aka "east".<br>

<h2>1-state 2-colour hex turmites</h2>

<br>
Excluding duplicates, turmites that resolve to periodic behaviour by tick 63, and two turmites each of which builds a 2-way highway right from tick 0, there are 7 non-trivial 1-state 2-colour hex turmites. Two are periodic, with saltuses (x, y) as given below:<br>

<table>
<tr><th>My notation</th><th>Golly notation</th><th>preperiod</th><th>period</th><th>x</th><th>y</th></tr>
<tr><td>hBr0Af0</td><td>{{{1,4,0},{0,1,0}}}</td><td>4806191</td><td>288</td><td>-7</td><td>-6</td></tr>
<tr><td>hBs0Al0</td><td>{{{1,16,0},{0,2,0}}}</td><td>5528572</td><td>62976</td><td>-2</td><td>-94</td></tr>
</table>

hBr0Al0 {{{1,4,0},{0,2,0}}} builds a shape roughly bounded by a dodecagon with five acute points. I call this shape, and other similar shapes made by similar hex turmites, crowns. Though the outer boundary remains relatively simple, the colouring of the interior always contains chaotic elements. It is notable that, despite all this complexity, the turmite maintains bilateral symmetry. This phenomenon also occurs with some square-grid turmites, but only with turmites with at least four rules, e.g. the 1-state 4-colour turmites sBr0Cr0Dl0Al0 {{{1,2,0},{2,2,0},{3,8,0},{0,8,0}}} and sBr0Cl0Dl0Ar0 {{{1,2,0},{2,8,0},{3,8,0},{0,2,0}}}. This hex turmite achieves this with two rules (1 state and 2 colours).<br>
<br>
The other four 1-state 2-colour hex turmites, listed below, are so far unresolved.<br>

<table>
<tr><th>My notation</th><th>Golly notation</th><th>ticks run</th><th>notes</th></tr>
<tr><td>hBr0As0</td><td>{{{1,4,0},{0,16,0}}}</td><td>100G</td><td></td></tr>
<tr><td>hBr0Ap0</td><td>{{{1,4,0},{0,8,0}}}</td><td>100G</td><td></td></tr>
<tr><td>hBs0Ar0</td><td>{{{1,16,0},{0,4,0}}}</td><td>100G</td><td></td></tr>
<tr><td>hBs0Bf0</td><td>{{{1,16,0},{1,1,0}}}</td><td>100G</td><td></td></tr>
</table>

<h2>1-state 3-colour hex turmites</h2>
<br>
For a list of 1-state 3-colour hex turmites which I have not resolved, see <a href='UnresolvedHexTurmites1s3c'>UnresolvedHexTurmites1s3c</a>.<br>
<br>
<h3>Periodic 1-state 3-colour hex turmites</h3>
Among the 1-state 3-colour hex turmites whose behaviour eventually becomes periodic, the following are notable:<br>
<table>
<tr><th>My notation</th><th>Golly notation</th><th>preperiod</th><th>period</th><th>x</th><th>y</th><th>notes</th></tr>
<tr><td>hBr0Cs0Al0</td><td>{{{1,4,0},{2,16,0},{0,2,0}}}</td><td>774591929</td><td>100</td><td>1</td><td>3</td><td>Highest preperiod found so far</td></tr>
<tr><td>hBs0Cl0Bf0</td><td>{{{1,16,0},{2,2,0},{1,1,0}}}</td><td>158742520</td><td>119</td><td>-3</td><td>1</td></tr>
<tr><td>hBr0Cl0Au0</td><td>{{{1,4,0},{2,2,0},{0,32,0}}}</td><td>0</td><td>31452</td><td>0</td><td>0</td><td>After 31452 ticks, the turmite restores its direction and all 24 visited hexes to their starting state, and returns to its origin.</td></tr>
<tr><td>hBu0Cr0Cl0</td><td>{{{1,32,0},{2,4,0},{2,2,0}}}</td><td>44897</td><td>6</td><td>0</td><td>0</td><td>Stuck in a loop of 6 hexes coloured C.</td></tr>
</table>

<h3>Other resolved 1-state 3-colour hex turmites</h3>

Some more miscellaneous interesting resolved turmites.

hBu0Cr0Bl0 {{{1,32,0},{2,4,0},{1,2,0}}} makes a pattern that is always basically symmetrical about one axis; this becomes gradually more like a Star of David.<br>
<br>
hBs0Cs0Cf0 {{{1,16,0},{2,16,0},{2,1,0}}} A 6-pointed star, all in C except that some boundary hexes are B. Macroscopically it has the symmetry of the equilateral triangle, though at a cell level its only symmetry is about the true vertical axis. The boundary of each pair of legs is a discrete approximation to an ellipse, the length of each leg being proportional to the square of the body's width. Its area varies as t^(3/4). The legs' lengths vary as t^(1/2).<br>
<br>

<h2>1-state 4-colour hex turmites</h2>
For a list of 1-state 4-colour hex turmites which I have not resolved, see <a href='UnresolvedHexTurmites1s4c'>UnresolvedHexTurmites1s4c</a>.<br>
<br>
<h3>Periodic 1-state 4-colour hex turmites</h3>
Among the 1-state 4-colour hex turmites whose behaviour eventually becomes periodic, the following are notable in taking a long time (>100M) to resolve:<br>
<table>
<tr><th>My notation</th><th>Golly notation</th><th>preperiod</th><th>period</th><th>x</th><th>y</th><th>notes</th></tr>
<tr><td>hBr0Cf0Dl0Ar0</td><td>{{{1,4,0},{2,1,0},{3,2,0},{0,4,0}}}</td><td>1173099793</td><td>40</td><td>-2</td><td>-1</td><td></td></tr>
<tr><td>hBr0Cf0Dl0Ap0</td><td>{{{1,4,0},{2,1,0},{3,2,0},{0,8,0}}}</td><td>5550308320</td><td>108</td><td>1</td><td>4</td><td></td></tr>
<tr><td>hBr0Cf0Ds0Af0</td><td>{{{1,4,0},{2,1,0},{3,16,0},{0,1,0}}}</td><td>5479715065</td><td>132</td><td>1</td><td>4</td><td></td></tr>
<tr><td>hBr0Cr0Dr0Af0</td><td>{{{1,4,0},{2,4,0},{3,4,0},{0,1,0}}}</td><td>1020964081</td><td>98</td><td>-2</td><td>-1</td><td></td></tr>
<tr><td>hBr0Cr0Df0Cs0</td><td>{{{1,4,0},{2,4,0},{3,1,0},{2,16,0}}}</td><td>3965847188</td><td>716</td><td>-9</td><td>0</td><td></td></tr>
<tr><td>hBr0Cr0Ds0As0</td><td>{{{1,4,0},{2,4,0},{3,16,0},{0,16,0}}}</td><td>3561651478</td><td>194</td><td>-2</td><td>0</td><td></td></tr>
<tr><td>hBr0Cp0Dr0Af0</td><td>{{{1,4,0},{2,8,0},{3,4,0},{0,1,0}}}</td><td>842799569</td><td>185</td><td>5</td><td>0</td><td></td></tr>
<tr><td>hBr0Cp0Ds0Al0</td><td>{{{1,4,0},{2,8,0},{3,16,0},{0,2,0}}}</td><td>467433144</td><td>137</td><td>-4</td><td>-2</td><td></td></tr>
<tr><td>hBr0Cs0Df0Bu0</td><td>{{{1,4,0},{2,16,0},{3,1,0},{1,32,0}}}</td><td>2950286036</td><td>123</td><td>1</td><td>-2</td><td></td></tr>
<tr><td>hBr0Cs0Dr0Af0</td><td>{{{1,4,0},{2,16,0},{3,4,0},{0,1,0}}}</td><td>323335518</td><td>27</td><td>1</td><td>1</td><td></td></tr>
<tr><td>hBs0Cf0Df0Bp0</td><td>{{{1,16,0},{2,1,0},{3,1,0},{1,8,0}}}</td><td>425579546</td><td>73</td><td>-2</td><td>0</td><td></td></tr>
<tr><td>hBs0Cf0Dp0Cr0</td><td>{{{1,16,0},{2,1,0},{3,8,0},{2,4,0}}}</td><td>3616327572</td><td>70</td><td>2</td><td>2</td><td></td></tr>
<tr><td>hBs0Cl0Df0Af0</td><td>{{{1,16,0},{2,2,0},{3,1,0},{0,1,0}}}</td><td>4469645622</td><td>30</td><td>1</td><td>1</td><td></td></tr>
<tr><td>hBs0Cl0Ds0Bf0</td><td>{{{1,16,0},{2,2,0},{3,16,0},{1,1,0}}}</td><td>764972819</td><td>92</td><td>-3</td><td>-2</td><td></td></tr>
<tr><td>hBs0Cr0Dl0Af0</td><td>{{{1,16,0},{2,4,0},{3,2,0},{0,1,0}}}</td><td>3112357427</td><td>29</td><td>0</td><td>1</td><td></td></tr>
<tr><td>hBs0Cr0Df0Bp0</td><td>{{{1,16,0},{2,4,0},{3,1,0},{1,8,0}}}</td><td>1623221015</td><td>27</td><td>0</td><td>1</td><td></td></tr>
<tr><td>hBs0Cr0Dr0Ar0</td><td>{{{1,16,0},{2,4,0},{3,4,0},{0,4,0}}}</td><td>705361184</td><td>85</td><td>-1</td><td>-1</td><td></td></tr>
<tr><td>hBs0Cr0Ds0Al0</td><td>{{{1,16,0},{2,4,0},{3,16,0},{0,2,0}}}</td><td>958740998</td><td>106</td><td>-2</td><td>-2</td><td></td></tr>
<tr><td>hBs0Cr0Dp0Bu0</td><td>{{{1,16,0},{2,4,0},{3,8,0},{1,32,0}}}</td><td>5410020710</td><td>115</td><td>2</td><td>0</td><td></td></tr>
<tr><td>hBs0Cp0Dl0As0</td><td>{{{1,16,0},{2,8,0},{3,2,0},{0,16,0}}}</td><td>580868961</td><td>50</td><td>-1</td><td>0</td><td></td></tr>
<tr><td>hBs0Cs0Ds0Cr0</td><td>{{{1,16,0},{2,16,0},{3,16,0},{2,4,0}}}</td><td>103767767</td><td>1325</td><td>-3</td><td>3</td><td></td></tr>
<tr><td>hBs0Cu0Dp0Al0</td><td>{{{1,16,0},{2,32,0},{3,8,0},{0,2,0}}}</td><td>3398213240</td><td>632</td><td>8</td><td>6</td><td></td></tr>
<tr><td>hBu0Cs0Dl0Bp0</td><td>{{{1,32,0},{2,16,0},{3,2,0},{1,8,0}}}</td><td>414163771</td><td>49</td><td>1</td><td>0</td><td></td></tr>
<tr><td>hBu0Cs0Dp0As0</td><td>{{{1,32,0},{2,16,0},{3,8,0},{0,16,0}}}</td><td>391373751</td><td>22368</td><td>-31</td><td>-10</td><td></td></tr>
<tr><td>hBu0Cs0Ds0Cp0</td><td>{{{1,32,0},{2,16,0},{3,16,0},{2,8,0}}}</td><td>1621271084</td><td>995</td><td>3</td><td>2</td><td></td></tr>
<tr><td>hBu0Cu0Dr0Ap0</td><td>{{{1,32,0},{2,32,0},{3,4,0},{0,8,0}}}</td><td>552210023</td><td>1248</td><td>-7</td><td>-5</td><td></td></tr>
</table>

Among these periodic turmites, the one of greatest period is hBs0Cp0Du0Al0 {{{1,16,0},{2,8,0},{3,32,0},{0,2,0}}}, of preperiod 45047511 and period 352688. Its saltus of -8,133 (length ~137) is also the longest.<br>
<br>
The turmite hBu0Cr0Du0Bl0 {{{1,32,0},{2,4,0},{3,32,0},{1,2,0}}}, at tick 9075991, for the 96th and last time, visits a new hex. From this point on, it is trapped: its behaviour has period 139572 and saltus 0,0.

<h2>Other resolved 1-state 4-colour hex turmites</h2>

Several of these turmites make double highways. Of these, hBr0Cs0Ds0Df0 {{{1,4,0},{2,16,0},{3,16,0},{3,1,0}}} is notable in not resolving to double-highway-building until ~9,475M ticks, a record which surpasses all the above turmites which make classic single highways.<br>
<br>
hBr0Cl0Dl0Bu0 {{{1,4,0},{2,2,0},{3,2,0},{1,32,0}}} makes a pattern within a basically regular hexagonal boundary, mostly B and C. Most B/C boundaries are parallel to the nearest side of the outer boundary, but there are occasional chaotic regions.<br>
<br>
hBr0Cr0Dp0Ap0 {{{1,4,0},{2,4,0},{3,8,0},{0,8,0}}} makes a pattern, of density 3/4, macroscopically symmetrical about an axis in a direction at right angles to the turmite's initial direction, just like sBr0Cr0Dl0Al0 and sBr0Cl0Dl0Ar0. It grows within a slowly-growing hexagonal boundary.<br>
<br>
hBs0Cr0Du0Df0 {{{1,16,0},{2,4,0},{3,32,0},{3,1,0}}} makes two diametrically-opposed 60-degree wedges in D by ~4,160,000 ticks.<br>
<br>
hBs0Cs0Df0Cf0 {{{1,16,0},{2,16,0},{3,1,0},{2,1,0}}} builds the same 6-legged shape as hBs0Cs0Cf0 {{{1,16,0},{2,16,0},{2,1,0}}}, but with the hexes coloured C and D in an interesting pattern.<br>
<br>
hBs0Cs0Dl0Al0 {{{1,16,0},{2,16,0},{3,2,0},{0,2,0}}} makes a pattern, of density 3/4, macroscopically symmetrical about an axis in a direction at right angles to the turmite's initial direction. Its pattern's asymptotic shape, to judge from the shape at 10G, appears to be similar to that of sBr0Cr0Dl0Al0 t14r120220380080 {{{1,2,0},{2,2,0},{3,8,0},{0,8,0}}}.

It seems that each of the following turmites eventually ceases to visit new hexes, but continues to behave chaotically thereafter; until tick 10G, at any rate. This cannot be actually true, of course; the turmite must either continually visit new hexes, or else get trapped.

hBr0Cr0Dl0Bu0 {{{1,4,0},{2,4,0},{3,2,0},{1,32,0}}} By tick 39830964 it has visited 9328 hexes. Indeed, after its return to its origin at tick 39840360, it rarely ventures far from there.<br>
<br>
hBr0Cu0Df0Bf0 {{{1,4,0},{2,32,0},{3,1,0},{1,1,0}}} This turmite builds a chaotic interior, and also frequently grows hexagonal spirals rooted to spots on the boundary. The building of each such spiral typically stops when it runs into something else. One particular spiral grows quite big by 1G. By 3G it has visited 140123 hexes. By 100G it has not visited any more -- is it now trapped?<br>
<br>
hBr0Cu0Du0Al0 {{{1,4,0},{2,32,0},{3,32,0},{0,2,0}}} By tick 20177, it has visited 72 hexes.

<h2>2-state 2-colour hex turmites</h2>
<br>
Each 2-state 2-colour hex turmite has been run until resolved or for 1G ticks. Of these turmites, over 7000 are not resolved by 1G ticks.<br>
<br>
<h3>Periodic 2-state 2-colour hex turmites</h3>
Among the 2-state 2-colour hex turmites whose behaviour eventually becomes periodic, the following are notable.<br>
<br>
(If the unresolved turmites were run further, it is very probable that some of them would beat these records.)<br>

<table>
<tr><th>My notation</th><th>Golly notation</th><th>preperiod</th><th>period</th><th>x</th><th>y</th><th>notes</th></tr>
<tr><td>hAs1As0;Bp1Ar0</td><td>{{{0,16,1},{0,16,0}},{{1,8,1},{0,4,0}}}</td><td>114096255</td><td>10401634</td><td>720</td><td>115</td><td>Longest period known.</td></tr>
<tr><td>hAr1Af0;Bl1Ap0</td><td>{{{0,4,1},{0,1,0}},{{1,2,1},{0,8,0}}}</td><td>230798188</td><td>8727997</td><td>-245</td><td>1204</td><td>Longest saltus known: sqrt 1804621 ~ 1343</td></tr>
<tr><td>hBr1As1;Bu0Ar0</td><td>{{{1,4,1},{0,16,1}},{{1,32,0},{0,4,0}}}</td><td>410428084</td><td>1364196</td><td>-255</td><td>-297</td><td></td></tr>
<tr><td>hBf1Ar0;Br0As1</td><td>{{{1,1,1},{0,4,0}},{{1,4,0},{0,16,1}}}</td><td>986640707</td><td>1530</td><td>-4</td><td>11</td><td>Longest preperiod known.</td></tr>
<tr><td>
</table>

<h3>Other resolved 2-state 2-colour hex turmites</h3>

<br>
Here are some interesting turmites from among the resolved ones.<br>
<br>

<table>
<tr><th>My notation</th><th>Golly notation</th><th>notes</th></tr>
<tr><td>hAr1Af0;Bp0As1</td><td>{{{0,4,1},{0,1,0}},{{1,8,0},{0,16,1}}}</td><td>90° wedge
<tr><td>hAs1Bu1;Bf0Bp0</td><td>{{{0,16,1},{1,32,1}},{{1,1,0},{1,8,0}}}</td><td>Four 5-hex-wide highways.</td></tr>
<tr><td>hBr0Bf1;Bf0Au0</td><td>{{{1,4,0},{1,1,1}},{{1,1,0},{0,32,0}}}</td><td>Highway after several attempts at highways and wedges.</td></tr>
<tr><td>hBr0Bf1;Bu0Af0</td><td>{{{1,4,0},{1,1,1}},{{1,32,0},{0,1,0}}}</td><td>Two opposing 60° wedges</td></tr>
<tr><td>hBs0Af1;Bp1Bf0</td><td>{{{1,16,0},{0,1,1}},{{1,8,1},{1,1,0}}}</td><td>60° wedge</td></tr>
</table>

